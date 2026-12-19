# Terraform Functions

Terraform functions are built-in operations used to transform values, manipulate strings, process collections, perform calculations, encode data, and work with files.

Functions make Terraform configurations more expressive and reduce the need for repetitive manual transformations.

# 🗁 What Are Terraform Functions?

A function accepts one or more arguments, processes them, and returns a result.

General syntax:

```hcl
function_name(argument1, argument2, ...)
```

Example:

```hcl
locals {
  server_name = lower("WEB-SERVER")
  server_count = max(2, 4, 6)
}
```

Results:

```hcl
server_name  = "web-server"
server_count = 6
```

Functions can be used in:

* Input variable defaults.
* Local values.
* Resource arguments.
* Output values.
* Variable validation rules.
* Conditional expressions.
* For expressions.
* Module configurations.

# 🗁 String Functions

String functions manipulate and transform text values.

**`lower()`**

Converts a string to lowercase.

```hcl
locals {
  environment = lower("PRODUCTION")
}
```

Result:

```text
production
```

**`upper()`**

Converts a string to uppercase.

```hcl
locals {
  environment = upper("production")
}
```

Result:

```text
PRODUCTION
```

**`title()`**

Converts the first letter of each word to uppercase.

```hcl
locals {
  project_name = title("web application platform")
}
```

Result:

```text
Web Application Platform
```

**`trim()`**

Removes specified characters from both ends of a string.

```hcl
locals {
  cleaned_name = trim("___web-server___", "_")
}
```

Result:

```text
web-server
```

**`trimspace()`**

Removes whitespace from the beginning and end of a string.

```hcl
locals {
  environment = trimspace("  production  ")
}
```

Result:

```text
production
```

**`replace()`**

Replaces matching substrings.

```hcl
locals {
  server_name = replace("web_server", "_", "-")
}
```

Result:

```text
web-server
```

**`split()`**

Splits a string into a list using a separator.

```hcl
locals {
  environments = split(",", "development,staging,production")
}
```

Result:

```hcl
[
  "development",
  "staging",
  "production"
]
```

**`join()`**

Combines list elements into a single string.

```hcl
locals {
  environment = join("-", [
    "web",
    "production",
    "server"
  ])
}
```

Result:

```text
web-production-server
```

**`substr()`**

Extracts a substring using a starting index and length.

```hcl
locals {
  short_name = substr("production-server", 0, 10)
}
```

Result:

```text
production
```

**`format()`**

Creates formatted strings using format specifiers.

```hcl
locals {
  server_name = format(
    "%s-%s-%02d",
    "web",
    "production",
    3
  )
}
```

Result:

```text
web-production-03
```

**`formatlist()`**

Applies a format string to each element in a list.

```hcl
locals {
  server_names = formatlist(
    "server-%02d",
    [1, 2, 3]
  )
}
```

Result:

```hcl
[
  "server-01",
  "server-02",
  "server-03"
]
```

**`startswith()` and `endswith()`**

Check whether a string starts or ends with a particular substring.

```hcl
locals {
  is_web_server = startswith("web-production", "web")
  is_production = endswith("web-production", "production")
}
```

Both expressions return `true`.

# 🗁 Numeric Functions

Numeric functions perform calculations and manipulate numbers.

| Function | Purpose |
|---|---|
| `abs()` | Returns the absolute value. |
| `ceil()` | Rounds upward to the nearest integer. |
| `floor()` | Rounds downward to the nearest integer. |
| `max()` | Returns the largest number. |
| `min()` | Returns the smallest number. |
| `pow()` | Raises a number to a power. |
| `log()` | Calculates a logarithm. |
| `parseint()` | Parses an integer using a specified base. |

Examples:

```hcl
locals {
  absolute_value = abs(-25)
  rounded_up     = ceil(4.2)
  rounded_down   = floor(4.8)

  maximum_value = max(10, 20, 30)
  minimum_value = min(10, 20, 30)

  power_value = pow(2, 3)
  log_value   = log(100, 10)

  parsed_value = parseint("FF", 16)
}
```

Results:

```hcl
absolute_value = 25
rounded_up     = 5
rounded_down   = 4

maximum_value = 30
minimum_value = 10

power_value  = 8
log_value    = 2
parsed_value = 255
```

# 🗁 Collection Functions

Collection functions operate on lists, maps, sets, and other collection values.

**`length()`**

Returns the number of elements in a collection or the number of characters in a string.

```hcl
locals {
  server_count = length([
    "web",
    "api",
    "database"
  ])
}
```

Result:

```text
3
```

**`concat()`**

Combines multiple lists.

```hcl
locals {
  all_servers = concat(
    ["web", "api"],
    ["database", "cache"]
  )
}
```

Result:

```hcl
[
  "web",
  "api",
  "database",
  "cache"
]
```

**`flatten()`**

Flattens nested lists into a single list.

```hcl
locals {
  server_groups = flatten([
    ["web", "api"],
    ["database", "cache"],
    ["worker"]
  ])
}
```

Result:

```hcl
[
  "web",
  "api",
  "database",
  "cache",
  "worker"
]
```

**`distinct()`**

Removes duplicate elements while preserving the first occurrence of each value.

```hcl
locals {
  environments = distinct([
    "production",
    "development",
    "production",
    "staging"
  ])
}
```

Result:

```hcl
[
  "production",
  "development",
  "staging"
]
```

**`reverse()`**

Reverses the order of elements in a sequence.

```hcl
locals {
  reversed_servers = reverse([
    "web",
    "api",
    "database"
  ])
}
```

Result:

```hcl
[
  "database",
  "api",
  "web"
]
```

**`sort()`**

Sorts a list of strings lexicographically.

```hcl
locals {
  sorted_servers = sort([
    "database",
    "web",
    "api"
  ])
}
```

Result:

```hcl
[
  "api",
  "database",
  "web"
]
```

**`contains()`**

Checks whether a collection contains a specific value.

```hcl
locals {
  supported_environment = contains(
    ["development", "staging", "production"],
    "production"
  )
}
```

Result:

```text
true
```

**`distinct()` and `toset()`**

Both can help eliminate duplicates, but they have different behavior.

```hcl
locals {
  unique_list = distinct([
    "web",
    "api",
    "web"
  ])

  unique_set = toset([
    "web",
    "api",
    "web"
  ])
}
```

`distinct()` returns a list with the original first-occurrence ordering. `toset()` returns a set, which does not preserve ordering.

**`keys()`**

Returns the keys of a map or object.

```hcl
locals {
  server_types = {
    web      = "t3.micro"
    api      = "t3.small"
    database = "t3.medium"
  }

  server_names = keys(local.server_types)
}
```

**`values()`**

Returns the values of a map or object.

```hcl
locals {
  instance_types = values(local.server_types)
}
```

For maps, both `keys()` and `values()` use the same lexicographically sorted key order.

**`lookup()`**

Retrieves a value from a map using a key, with an optional default.

```hcl
locals {
  instance_types = {
    development = "t3.micro"
    production  = "t3.large"
  }

  selected_type = lookup(
    local.instance_types,
    "staging",
    "t3.small"
  )
}
```

Result:

```text
t3.small
```

**`merge()`**

Combines multiple maps or objects. Later arguments take precedence when keys overlap.

```hcl
locals {
  common_tags = {
    Project     = "platform"
    Environment = "development"
  }

  production_tags = {
    Environment = "production"
    ManagedBy   = "terraform"
  }

  final_tags = merge(
    local.common_tags,
    local.production_tags
  )
}
```

Result:

```hcl
{
  Project     = "platform"
  Environment = "production"
  ManagedBy   = "terraform"
}
```

**`zipmap()`**

Creates a map by combining a list of keys with a list of values.

```hcl
locals {
  server_names = ["web", "api", "database"]

  instance_types = [
    "t3.micro",
    "t3.small",
    "t3.medium"
  ]

  server_map = zipmap(
    local.server_names,
    local.instance_types
  )
}
```

**`element()`**

Returns an element at a given index, wrapping around when the index exceeds the collection length.

```hcl
locals {
  zones = [
    "us-east-1a",
    "us-east-1b"
  ]

  selected_zone = element(local.zones, 2)
}
```

Result:

```text
us-east-1a
```

Direct indexing is usually preferable when wraparound behavior is not needed.

# 🗁 Encoding and Decoding Functions

Encoding functions convert values into specific representations.

**`jsonencode()`**

Converts a Terraform value into a JSON string.

```hcl
locals {
  application_config = {
    name        = "web-platform"
    environment = "production"
    port        = 8080
  }

  application_json = jsonencode(
    local.application_config
  )
}
```

**`jsondecode()`**

Converts a JSON string into a Terraform value.

```hcl
locals {
  configuration = jsondecode(
    "{\"environment\":\"production\",\"port\":8080}"
  )
}
```

**`base64encode()`**

Encodes a string using Base64.

```hcl
locals {
  encoded_value = base64encode("terraform")
}
```

**`base64decode()`**

Decodes a Base64-encoded string.

```hcl
locals {
  decoded_value = base64decode(
    "dGVycmFmb3Jt"
  )
}
```

**`yamlencode()`**

Converts a Terraform value into YAML.

```hcl
locals {
  application_yaml = yamlencode({
    application = "web"
    environment = "production"
    replicas    = 3
  })
}
```

**`yamldecode()`**

Converts YAML text into Terraform values.

```hcl
locals {
  configuration = yamldecode(<<-EOT
    application: web
    environment: production
    replicas: 3
  EOT
  )
}
```

Encoding functions are particularly useful when generating Kubernetes manifests, cloud-init configurations, and application configuration files.

# 🗁 Filesystem Functions

Filesystem functions read and process files available during Terraform configuration evaluation.

**`file()`**

Reads a file and returns its contents as a string.

```hcl
locals {
  user_data = file("${path.module}/scripts/setup.sh")
}
```

**`filebase64()`**

Reads a file and returns its Base64-encoded contents.

```hcl
locals {
  encoded_script = filebase64(
    "${path.module}/scripts/setup.sh"
  )
}
```

**`fileset()`**

Returns a set of file paths matching a pattern.

```hcl
locals {
  configuration_files = fileset(
    "${path.module}/config",
    "*.yaml"
  )
}
```

**`templatefile()`**

Renders a template file using supplied variables.

Example template file:

```text
# scripts/startup.sh.tftpl

#!/bin/bash

echo "Starting ${application_name}"
echo "Environment: ${environment}"
```

Terraform configuration:

```hcl
locals {
  startup_script = templatefile(
    "${path.module}/scripts/startup.sh.tftpl",
    {
      application_name = "web-platform"
      environment      = "production"
    }
  )
}
```

The resulting string contains the rendered template.

Filesystem functions generally operate on files that exist before Terraform begins evaluating the configuration. They should not be used to read files that are expected to be created later during the same apply operation.

# 🗁 Type Conversion Functions

Type conversion functions explicitly convert values into different Terraform types.

| Function | Result type |
|---|---|
| `tostring()` | String |
| `tonumber()` | Number |
| `tobool()` | Boolean |
| `tolist()` | List |
| `toset()` | Set |
| `tomap()` | Map |
| `totuple()` | Tuple |
| `tostring()` | String |

Examples:

```hcl
locals {
  server_count = tonumber("3")
  environment = tostring(100)
  enabled     = tobool("true")

  server_list = tolist([
    "web",
    "api"
  ])

  server_set = toset([
    "web",
    "api",
    "web"
  ])
}
```

Some conversions can fail when the supplied value cannot be represented by the requested type.

# 🗁 Date and Time Functions

Terraform includes functions for working with timestamps and date-related values.

**`timestamp()`**

Returns the current UTC timestamp.

```hcl
locals {
  deployment_time = timestamp()
}
```

The value is calculated during Terraform evaluation. Because it changes over time, using it directly in resource arguments can cause plans to show changes repeatedly.

**`formatdate()`**

Formats a timestamp according to Terraform's date format specification.

```hcl
locals {
  formatted_date = formatdate(
    "YYYY-MM-DD",
    "2026-11-29T10:30:00Z"
  )
}
```

**`timeadd()`**

Adds a duration to a timestamp.

```hcl
locals {
  expiration_time = timeadd(
    "2026-11-29T10:30:00Z",
    "24h"
  )
}
```

**`plantimestamp()`**

Returns the timestamp associated with the current Terraform plan.

```hcl
locals {
  plan_time = plantimestamp()
}
```

It can be useful when a stable timestamp for a particular plan is required.

# 🗁 IP Network Functions

Terraform includes functions for IP address and network calculations.

**`cidrsubnet()`**

Calculates a subnet address within a larger network.

Syntax:

```hcl
cidrsubnet(prefix, newbits, netnum)
```

Example:

```hcl
locals {
  subnet_a = cidrsubnet("10.0.0.0/16", 8, 0)
  subnet_b = cidrsubnet("10.0.0.0/16", 8, 1)
  subnet_c = cidrsubnet("10.0.0.0/16", 8, 2)
}
```

Results:

```hcl
subnet_a = "10.0.0.0/24"
subnet_b = "10.0.1.0/24"
subnet_c = "10.0.2.0/24"
```

**`cidrsubnets()`**

Calculates multiple consecutive subnet prefixes using specified additional network bits.

```hcl
locals {
  subnets = cidrsubnets(
    "10.0.0.0/16",
    8,
    8,
    8
  )
}
```

**`cidrhost()`**

Calculates an IP address within a CIDR range.

```hcl
locals {
  gateway_ip = cidrhost("10.0.1.0/24", 1)
}
```

Result:

```text
10.0.1.1
```

**`cidrnetmask()`**

Returns the network mask of an IPv4 CIDR prefix.

```hcl
locals {
  subnet_mask = cidrnetmask("10.0.1.0/24")
}
```

Result:

```text
255.255.255.0
```

These functions are especially useful when building reusable networking modules.

# 🗁 Hash and Cryptographic Functions

Terraform provides hashing functions for generating digests from input data.

Common functions include:

* `md5()`
* `sha1()`
* `sha256()`
* `sha512()`
* `base64sha256()`
* `base64sha512()`

Example:

```hcl
locals {
  configuration_hash = sha256(
    file("${path.module}/config/application.yaml")
  )
}
```

A hash can help identify content changes.

For example, a configuration hash can be used as part of a resource argument so that changes to a configuration file trigger an update.

```hcl
resource "example_resource" "application" {
  configuration_hash = sha256(
    file("${path.module}/config/application.yaml")
  )
}
```

The argument above is illustrative; actual resource arguments depend on the provider schema.

Hashing is not encryption. Hash functions should not be used as a replacement for secure password storage or secret management.

# 🗁 Sensitive and Error-Handling Functions

**`sensitive()`**

Marks a value as sensitive so Terraform redacts it in normal CLI output.

```hcl
locals {
  database_password = sensitive(
    var.database_password
  )
}
```

**`nonsensitive()`**

Removes the sensitive marking from a value.

```hcl
locals {
  visible_environment = nonsensitive(
    var.environment
  )
}
```

Use `nonsensitive()` only when revealing the value is intentional and safe.

**`try()`**

Returns the first expression that does not produce an error.

```hcl
locals {
  application_port = try(
    var.config.application.port,
    8080
  )
}
```

**`can()`**

Returns whether an expression can be evaluated without an error.

```hcl
locals {
  valid_number = can(
    tonumber(var.application_port)
  )
}
```

These functions are useful for normalizing uncertain input structures and validating expressions.

# 🗁 Collection and String Combination Example

The following example demonstrates several functions working together.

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

    worker = {
      instance_type = "t3.medium"
      environment   = "production"
    }
  }
}

locals {
  server_names = keys(var.servers)

  production_servers = {
    for name, server in var.servers :
    name => server
    if server.environment == "production"
  }

  production_server_count = length(
    local.production_servers
  )

  all_server_names = join(
    ", ",
    local.server_names
  )

  server_tags = {
    for name, server in var.servers :
    name => {
      Name        = "${name}-${server.environment}"
      Environment = upper(server.environment)
      Instance    = server.instance_type
    }
  }
}

output "production_servers" {
  value = local.production_servers
}

output "production_server_count" {
  value = local.production_server_count
}

output "server_names" {
  value = local.all_server_names
}

output "server_tags" {
  value = local.server_tags
}
```

This example demonstrates:

* `keys()` to retrieve map keys.
* `for` expressions to filter and transform objects.
* `length()` to count collection elements.
* `join()` to create a string from a list.
* `upper()` to transform environment names.
* String interpolation to construct resource names.

# 🗁 Function Reference and Documentation

Terraform provides an official function reference containing syntax, argument requirements, examples, and return types.

Official documentation:

* [Terraform Language Functions](https://developer.hashicorp.com/terraform/language/functions)
* [String Functions](https://developer.hashicorp.com/terraform/language/functions#string-functions)
* [Collection Functions](https://developer.hashicorp.com/terraform/language/functions#collection-functions)
* [Numeric Functions](https://developer.hashicorp.com/terraform/language/functions#numeric-functions)
* [Filesystem Functions](https://developer.hashicorp.com/terraform/language/functions#filesystem-functions)
* [Date and Time Functions](https://developer.hashicorp.com/terraform/language/functions#date-and-time-functions)
* [IP Network Functions](https://developer.hashicorp.com/terraform/language/functions#ip-network-functions)

# 🗁 Common Mistakes

**Confusing `join()` and `split()`**

* `join()` converts a list into a string.
* `split()` converts a string into a list.

**Using `merge()` with overlapping keys without considering precedence**

Later arguments override earlier values when keys are identical.

**Assuming `toset()` preserves list ordering**

Sets do not guarantee ordering. Convert to a sorted list if deterministic ordering is needed.

**Using `file()` for a file created during apply**

Terraform evaluates filesystem functions during configuration evaluation. A file generated later during apply is not reliably available to these functions.

**Using `timestamp()` in resource arguments without considering repeated changes**

A changing timestamp can produce recurring infrastructure differences.

**Treating hashes as encryption**

Hashing produces a digest; it does not provide reversible encryption or secure secret storage.

# 🗁 Best Practices

* Use built-in Terraform functions instead of implementing unnecessary external transformations.
* Prefer descriptive local values for complicated function calls.
* Use `merge()` carefully when combining configuration maps.
* Use `try()` and `can()` when handling optional or uncertain data.
* Use `jsonencode()` and `yamlencode()` for generating structured configuration.
* Use CIDR functions for consistent network address allocation.
* Avoid unnecessary timestamp expressions in managed resource arguments.
* Keep sensitive values protected and avoid exposing them through outputs or logs.
* Consult the official function reference when selecting unfamiliar functions.
* Run `terraform fmt` and `terraform validate` after changing configurations.

# 🗁 Summary

Terraform functions provide reusable operations for transforming and processing configuration values.

Important categories include:

* String manipulation.
* Numeric calculations.
* Collection transformations.
* JSON and YAML encoding.
* Filesystem operations.
* Date and time processing.
* IP network calculations.
* Hashing.
* Type conversion.
* Sensitive value handling and error handling.

A strong understanding of Terraform functions helps create cleaner, more dynamic, and reusable infrastructure configurations.
