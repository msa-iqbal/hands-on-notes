# Terraform Expressions

Terraform expressions are used to represent, calculate, transform, and reference values within configuration files. They allow infrastructure configurations to make decisions, combine data, generate dynamic values, and control resource behavior.

Expressions are fundamental to writing reusable, maintainable, and flexible Terraform configurations.

# 🗁 What Are Expressions?

An expression is a combination of values, references, operators, and function calls that Terraform evaluates to produce a result.

Example:

```hcl
variable "instance_count" {
  type    = number
  default = 2
}

locals {
  total_instances = var.instance_count * 2
}

output "total_instances" {
  value = local.total_instances
}
```

The expression:

```hcl
var.instance_count * 2
```

references a variable, performs multiplication, and produces a numeric result.

# 🗁 Types of Expressions

Terraform supports several expression categories:

| Expression type | Purpose |
|---|---|
| Literal expressions | Define constant values. |
| References | Access variables, resources, locals, and module outputs. |
| Operators | Perform arithmetic, comparison, and logical operations. |
| Conditional expressions | Select values based on conditions. |
| For expressions | Transform collections into new collections. |
| Splat expressions | Extract attributes from multiple elements. |
| Dynamic blocks | Generate repeated nested configuration blocks. |
| Function calls | Perform built-in operations. |
| String templates | Construct strings using interpolated values. |

# 🗁 Literal Expressions

Literal expressions represent values directly in configuration.

**String:**

```hcl
"production"
```

**Number:**

```hcl
100
```

**Boolean:**

```hcl
true
```

**Null:**

```hcl
null
```

**List:**

```hcl
["web", "api", "database"]
```

**Map:**

```hcl
{
  environment = "production"
  region      = "us-east-1"
}
```

**Object:**

```hcl
{
  name    = "web-server"
  enabled = true
  port    = 8080
}
```

Literal expressions are useful for defining fixed configuration values.

# 🗁 References

References allow one part of a Terraform configuration to access values defined elsewhere.

**Input variable reference:**

```hcl
var.instance_type
```

**Local value reference:**

```hcl
local.environment
```

**Resource attribute reference:**

```hcl
aws_instance.web.public_ip
```

**Module output reference:**

```hcl
module.network.vpc_id
```

**Data source reference:**

```hcl
data.aws_ami.ubuntu.id
```

References also establish implicit dependencies when one resource depends on another resource's attributes.

Example:

```hcl
resource "aws_security_group" "web" {
  name = "web-security-group"
}

resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  vpc_security_group_ids = [
    aws_security_group.web.id
  ]
}
```

Terraform recognizes that the instance depends on the security group because its ID is referenced.

# 🗁 Arithmetic Operators

Arithmetic operators perform mathematical calculations.

| Operator | Operation | Example |
|---|---|---|
| `+` | Addition | `10 + 5` |
| `-` | Subtraction | `10 - 5` |
| `*` | Multiplication | `10 * 5` |
| `/` | Division | `10 / 5` |
| `%` | Modulo | `10 % 3` |
| `-` | Negation | `-10` |

Example:

```hcl
locals {
  cpu_total    = 4 + 4
  memory_total = 16 * 2
  remainder    = 10 % 3
}
```

Arithmetic expressions are useful for calculating resource quantities, storage sizes, and configuration values.

# 🗁 Comparison Operators

Comparison operators evaluate relationships between values and return boolean results.

| Operator | Meaning |
|---|---|
| `==` | Equal |
| `!=` | Not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

Example:

```hcl
variable "environment" {
  type    = string
  default = "production"
}

locals {
  is_production = var.environment == "production"
  is_development = var.environment == "development"
}
```

These expressions can be used in conditional expressions and resource configuration.

# 🗁 Logical Operators

Logical operators combine or invert boolean expressions.

| Operator | Meaning |
|---|---|
| `&&` | Logical AND |
| `||` | Logical OR |
| `!` | Logical NOT |

Example:

```hcl
variable "environment" {
  type    = string
  default = "production"
}

variable "monitoring_enabled" {
  type    = bool
  default = true
}

locals {
  enable_alerts = (
    var.environment == "production" &&
    var.monitoring_enabled
  )
}
```

The expression evaluates to `true` only when both conditions are true.

# 🗁 Conditional Expressions

Conditional expressions select one of two values depending on a boolean condition.

Syntax:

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
  instance_type = (
    var.environment == "production"
    ? "t3.large"
    : "t3.micro"
  )
}
```

When the environment is production, Terraform selects `t3.large`. Otherwise, it selects `t3.micro`.

**Conditional resource configuration:**

```hcl
variable "enable_monitoring" {
  type    = bool
  default = true
}

resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  monitoring = var.enable_monitoring ? true : false
}
```

**Conditional resource creation:**

```hcl
variable "create_instance" {
  type    = bool
  default = true
}

resource "aws_instance" "web" {
  count = var.create_instance ? 1 : 0

  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}
```

When the condition is false, Terraform creates zero instances.

For optional resources, `count` and `for_each` are common mechanisms for controlling resource creation.

# 🗁 For Expressions

For expressions transform collections into new collections.

They can iterate over lists, tuples, sets, maps, and objects.

**Transform a list:**

```hcl
variable "servers" {
  type = list(string)

  default = [
    "web",
    "api",
    "database"
  ]
}

locals {
  uppercase_servers = [
    for server in var.servers : upper(server)
  ]
}
```

Result:

```hcl
[
  "WEB",
  "API",
  "DATABASE"
]
```

**Transform a map:**

```hcl
variable "server_types" {
  type = map(string)

  default = {
    web      = "t3.micro"
    api      = "t3.small"
    database = "t3.medium"
  }
}

locals {
  server_names = [
    for name, instance_type in var.server_types : name
  ]
}
```

**Create a new map:**

```hcl
locals {
  uppercase_types = {
    for name, instance_type in var.server_types :
    name => upper(instance_type)
  }
}
```

**Filter a collection:**

A `for` expression can include an `if` clause to filter elements.

```hcl
variable "ports" {
  type = list(number)

  default = [22, 80, 443, 3306, 5432]
}

locals {
  web_ports = [
    for port in var.ports : port
    if port == 80 || port == 443
  ]
}
```

Result:

```hcl
[80, 443]
```

**Transform objects:**

```hcl
variable "servers" {
  type = map(object({
    instance_type = string
    environment   = string
  }))

  default = {
    web = {
      instance_type = "t3.micro"
      environment   = "production"
    }

    api = {
      instance_type = "t3.small"
      environment   = "development"
    }
  }
}

locals {
  production_servers = {
    for name, server in var.servers :
    name => server
    if server.environment == "production"
  }
}
```

For expressions are especially useful for preparing resource arguments and transforming input variables.

# 🗁 Grouping Results with For Expressions

A `for` expression can group multiple elements under the same key by using the ellipsis (`...`) after the value expression.

Example:

```hcl
variable "servers" {
  type = list(object({
    name        = string
    environment = string
  }))

  default = [
    {
      name        = "web-1"
      environment = "production"
    },
    {
      name        = "web-2"
      environment = "production"
    },
    {
      name        = "api-1"
      environment = "development"
    }
  ]
}

locals {
  servers_by_environment = {
    for server in var.servers :
    server.environment => server.name...
  }
}
```

Result:

```hcl
{
  production = ["web-1", "web-2"]
  development = ["api-1"]
}
```

Grouping is useful when multiple objects share the same classification.

# 🗁 Splat Expressions

Splat expressions provide shorthand for accessing attributes across multiple elements of a collection.

Example:

```hcl
resource "aws_instance" "web" {
  count = 3

  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}

output "public_ips" {
  value = aws_instance.web[*].public_ip
}
```

The expression:

```hcl
aws_instance.web[*].public_ip
```

returns a list of public IP addresses.

Equivalent `for` expression:

```hcl
[
  for instance in aws_instance.web : instance.public_ip
]
```

Splat expressions are useful when working with resources created using `count`.

For resources created using `for_each`, a `for` expression is commonly used:

```hcl
output "server_ids" {
  value = {
    for name, instance in aws_instance.web :
    name => instance.id
  }
}
```

# 🗁 String Interpolation

String interpolation inserts expression results into strings.

Syntax:

```hcl
"Text ${expression} more text"
```

Example:

```hcl
variable "environment" {
  type    = string
  default = "production"
}

locals {
  server_name = "web-${var.environment}"
}
```

Result:

```text
web-production
```

**Multiple interpolations:**

```hcl
variable "project" {
  type    = string
  default = "platform"
}

variable "environment" {
  type    = string
  default = "production"
}

locals {
  resource_name = "${var.project}-${var.environment}-server"
}
```

Modern Terraform also supports template directives for conditional and iterative string generation.

# 🗁 Template Directives

Template directives control how Terraform generates strings.

**Conditional template directive:**

```hcl
variable "environment" {
  type    = string
  default = "production"
}

locals {
  message = <<-EOT
    %{ if var.environment == "production" }
    Production environment
    %{ else }
    Non-production environment
    %{ endif }
  EOT
}
```

**Iteration template directive:**

```hcl
variable "servers" {
  type = list(string)

  default = [
    "web",
    "api",
    "database"
  ]
}

locals {
  server_list = <<-EOT
    %{ for server in var.servers }
    - ${server}
    %{ endfor }
  EOT
}
```

Terraform template directives are particularly useful for generating configuration files and scripts.

# 🗁 Dynamic Blocks

Dynamic blocks generate repeated nested configuration blocks based on a collection.

They are useful when a resource accepts multiple nested blocks rather than a simple list or map argument.

Example:

```hcl
variable "ingress_rules" {
  type = list(object({
    from_port   = number
    to_port     = number
    protocol    = string
    cidr_blocks = list(string)
  }))

  default = [
    {
      from_port   = 80
      to_port     = 80
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    },
    {
      from_port   = 443
      to_port     = 443
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  ]
}

resource "aws_security_group" "web" {
  name = "web-security-group"

  dynamic "ingress" {
    for_each = var.ingress_rules

    content {
      from_port   = ingress.value.from_port
      to_port     = ingress.value.to_port
      protocol    = ingress.value.protocol
      cidr_blocks = ingress.value.cidr_blocks
    }
  }
}
```

In this example:

* `dynamic "ingress"` defines the nested block to generate.
* `for_each` specifies the collection to iterate over.
* `content` defines the contents of each generated block.
* `ingress.value` accesses the current element.

Dynamic blocks reduce repetitive configuration when the number of nested blocks depends on input data.

They should not be used unnecessarily when a resource already supports a direct list or map argument.

# 🗁 Collection Expressions

Terraform provides expressions for accessing and transforming collections.

**List indexing:**

```hcl
locals {
  environments = ["development", "staging", "production"]

  first_environment = local.environments[0]
}
```

Terraform uses zero-based indexing.

**Map access:**

```hcl
locals {
  instance_types = {
    development = "t3.micro"
    production  = "t3.large"
  }

  production_type = local.instance_types["production"]
}
```

**Object attribute access:**

```hcl
locals {
  server = {
    name = "web-server"
    port = 8080
  }

  server_port = local.server.port
}
```

**Membership test:**

```hcl
locals {
  supported_regions = [
    "us-east-1",
    "us-west-2"
  ]

  region_supported = contains(
    local.supported_regions,
    "us-east-1"
  )
}
```

# 🗁 Type Conversion Expressions

Terraform supports explicit type conversion functions.

Examples:

```hcl
locals {
  string_value  = tostring(100)
  number_value  = tonumber("250")
  boolean_value = tobool("true")
  list_value    = tolist(["web", "api"])
  set_value     = toset(["web", "api"])
  map_value     = tomap({
    environment = "production"
  })
}
```

Type conversions are useful when values originate from external inputs or need to match a resource's expected type.

Terraform also performs automatic conversions in certain contexts, but explicit conversions make configuration intent clearer.

# 🗁 Null Expressions

The `null` value represents the absence of a value.

Terraform often interprets `null` as an omitted optional argument.

Example:

```hcl
variable "key_name" {
  type     = string
  default  = null
  nullable = true
}

resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
  key_name      = var.key_name
}
```

If `key_name` is `null`, Terraform treats the argument as omitted where the provider schema permits that behavior.

Null values are useful for optional configuration and conditional arguments.

# 🗁 try and can Expressions

Terraform provides `try` and `can` for handling expressions that might fail.

**The `try` function:**

`try` evaluates expressions in order and returns the first one that does not produce an error.

```hcl
variable "config" {
  type = any

  default = {
    application = {
      port = 8080
    }
  }
}

locals {
  application_port = try(
    var.config.application.port,
    3000
  )
}
```

If the first expression cannot be evaluated, Terraform uses `3000`.

**The `can` function:**

`can` returns a boolean indicating whether an expression can be evaluated without an error.

```hcl
variable "port" {
  type    = any
  default = 8080
}

locals {
  valid_port = can(tonumber(var.port))
}
```

`can` is useful in validation conditions and input checks.

Example:

```hcl
variable "environment" {
  type = string

  validation {
    condition = contains(
      ["development", "staging", "production"],
      var.environment
    )

    error_message = "Environment must be development, staging, or production."
  }
}
```

# 🗁 Operator Precedence

Terraform evaluates operators according to precedence rules.

For example:

```hcl
locals {
  result = 10 + 5 * 2
}
```

Multiplication is evaluated before addition, producing `20`.

Parentheses can make the intended order explicit:

```hcl
locals {
  result = (10 + 5) * 2
}
```

This produces `30`.

Use parentheses when expressions become complex or when evaluation order is not immediately obvious.

# 🗁 Expressions in Resource Arguments

Expressions allow resource configurations to adapt to input values.

Example:

```hcl
variable "environment" {
  type    = string
  default = "production"
}

locals {
  instance_type = (
    var.environment == "production"
    ? "t3.large"
    : "t3.micro"
  )

  disk_size = (
    var.environment == "production"
    ? 100
    : 20
  )
}

resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = local.instance_type

  root_block_device {
    volume_size = local.disk_size
    volume_type = "gp3"
  }

  tags = {
    Environment = var.environment
    Name        = "web-${var.environment}"
  }
}
```

The same configuration can adapt its infrastructure settings based on the selected environment.

# 🗁 Common Mistakes

**Using the wrong reference type**

Incorrect:

```hcl
value = local.instance_type
```

when `instance_type` is declared as an input variable.

Correct:

```hcl
value = var.instance_type
```

Use `var`, `local`, `module`, `data`, and resource references according to where the value is defined.

**Using an invalid list index**

Incorrect:

```hcl
locals {
  environments = ["development", "production"]
  selected     = local.environments[5]
}
```

The requested index does not exist.

**Confusing `count` and `for_each` references**

Resources created with `count` use numeric indexes:

```hcl
aws_instance.web[0].id
```

Resources created with `for_each` use keys:

```hcl
aws_instance.web["production"].id
```

**Using dynamic blocks for ordinary arguments**

If a resource supports an argument such as `cidr_blocks` as a list, use the list directly instead of generating unnecessary nested blocks.

**Ignoring type mismatches**

A string and a number are different types. Convert values explicitly when required.

# 🗁 Best Practices

* Use expressions to eliminate repetitive configuration.
* Prefer meaningful local values for complex expressions.
* Use conditional expressions for simple branching.
* Use `for` expressions to transform and filter collections.
* Use dynamic blocks only when repeated nested blocks are required.
* Prefer explicit type conversions when input types are uncertain.
* Use `try` and `can` for controlled error handling.
* Keep expressions readable and avoid unnecessary nesting.
* Use parentheses to clarify complex operator combinations.
* Validate configuration with `terraform validate`.

# 🗁 Summary

Terraform expressions make infrastructure configurations dynamic and reusable.

Important concepts include:

* Literal expressions and references.
* Arithmetic, comparison, and logical operators.
* Conditional expressions.
* For expressions and grouping.
* Splat expressions.
* String interpolation and template directives.
* Dynamic blocks.
* Collection access and type conversions.
* Null values.
* `try` and `can` for handling potentially invalid expressions.

A strong understanding of expressions is essential for building flexible Terraform configurations and reusable infrastructure modules.
