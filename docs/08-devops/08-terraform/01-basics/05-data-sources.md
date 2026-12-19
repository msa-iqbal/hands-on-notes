# Terraform Data Sources

Terraform data sources allow Terraform to retrieve information about existing infrastructure and external resources.

Unlike managed resources, data sources do not create or manage the lifecycle of the objects they read.

They provide information that can be used by other Terraform resources, modules, variables, and outputs.

Examples include:

* Retrieving an existing cloud virtual network
* Looking up an existing machine image
* Reading DNS records
* Retrieving information about an existing storage bucket
* Looking up availability zones
* Reading information from external APIs

Data sources are especially useful when infrastructure is shared between multiple teams or managed by different Terraform projects.

# 🗁 Resource vs Data Source

Resources and data sources serve different purposes.

| Feature | Resource | Data Source |
|---|---|---|
| Purpose | Manage infrastructure | Retrieve information |
| Creates infrastructure | Yes, when required | No |
| Updates infrastructure | Yes | No |
| Deletes infrastructure | Yes | No |
| Configuration keyword | `resource` | `data` |
| Lifecycle management | Terraform-managed | Read-only lookup |

Resource example:

```hcl
resource "aws_s3_bucket" "application" {
  bucket = "company-application-storage"
}
```

Data source example:

```hcl
data "aws_s3_bucket" "existing" {
  bucket = "company-existing-storage"
}
```

The resource manages a bucket, while the data source retrieves information about an existing bucket.

# 🗁 Data Source Block Structure

The general syntax is:

```hcl
data "<DATA_SOURCE_TYPE>" "<LOCAL_NAME>" {
  argument = value
}
```

Example:

```hcl
data "aws_availability_zones" "available" {
  state = "available"
}
```

The block contains:

| Element | Description |
|---|---|
| `data` | Terraform data source keyword |
| `aws_availability_zones` | Data source type |
| `available` | Local data source name |
| `state` | Data source argument |

# 🗁 Accessing Data Source Attributes

Data source attributes can be referenced using:

```hcl
data.<DATA_SOURCE_TYPE>.<LOCAL_NAME>.<ATTRIBUTE>
```

Example:

```hcl
data "aws_availability_zones" "available" {
  state = "available"
}

output "availability_zones" {
  value = data.aws_availability_zones.available.names
}
```

The expression:

```hcl
data.aws_availability_zones.available.names
```

returns the availability zone names retrieved by the provider.

# 🗁 Data Source Execution

Terraform reads data sources during the planning or application process, depending on when their arguments and dependencies can be resolved.

A data source may be read during planning when all its input values are known.

If its arguments depend on values that are not yet known, or it depends on resources that must change first, Terraform may defer the read until apply.

```mermaid
flowchart TD
    A["Terraform Configuration"] --> B["Identify Data Sources"]
    B --> C["Evaluate Input Arguments"]
    C --> D{"All Inputs Known?"}
    D -->|Yes| E["Read During Planning"]
    D -->|No| F["Defer Read Until Apply"]
    E --> G["Provider Queries External API"]
    F --> G
    G --> H["Return Data"]
    H --> I["Use Attributes in Configuration"]
```

# 🗁 AWS Availability Zones

Availability zones are isolated locations within a cloud region.

Terraform can retrieve the available AWS availability zones using a data source.

Example:

```hcl
data "aws_availability_zones" "available" {
  state = "available"
}

output "zones" {
  value = data.aws_availability_zones.available.names
}
```

The returned names can be used when configuring infrastructure across multiple availability zones.

Example:

```hcl
resource "aws_subnet" "public" {
  availability_zone = data.aws_availability_zones.available.names[0]
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.1.0/24"
}
```

The example assumes that the referenced VPC resource exists in the same module and that at least one availability zone is returned.

# 🗁 AWS AMI Lookup

Amazon Machine Images (AMIs) provide the operating system and software configuration used to launch EC2 instances.

Instead of hardcoding an AMI identifier, Terraform can retrieve an appropriate image using a data source.

Example:

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true

  owners = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}
```

Use the retrieved AMI:

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
}
```

The data source searches for an image matching the specified criteria.

For production systems, consider pinning or validating the selected image rather than allowing an uncontrolled image change.

# 🗁 AWS VPC Lookup

A data source can retrieve information about an existing VPC.

Example:

```hcl
data "aws_vpc" "existing" {
  id = "vpc-0123456789abcdef0"
}
```

Use its attributes:

```hcl
output "existing_vpc_cidr" {
  value = data.aws_vpc.existing.cidr_block
}
```

The VPC remains managed by its existing owner or infrastructure workflow.

Terraform only reads its information through this data source.

# 🗁 Filtering Data Sources

Many provider data sources support filtering to identify the required object.

Example:

```hcl
data "aws_vpc" "production" {
  filter {
    name   = "tag:Environment"
    values = ["production"]
  }

  filter {
    name   = "state"
    values = ["available"]
  }
}
```

Filters depend on the provider and data source schema.

When filtering, ensure that the lookup identifies the intended object unambiguously.

# 🗁 Using Data Sources with Resources

A common pattern is retrieving existing infrastructure and using its attributes when creating new infrastructure.

Example:

```hcl
data "aws_vpc" "existing" {
  id = var.vpc_id
}

resource "aws_subnet" "application" {
  vpc_id     = data.aws_vpc.existing.id
  cidr_block = "10.0.10.0/24"

  tags = {
    Name = "application-subnet"
  }
}
```

This approach allows one Terraform configuration to consume infrastructure managed elsewhere.

# 🗁 Data Sources with Variables

Variables make data source lookups reusable.

Example:

```hcl
variable "vpc_id" {
  description = "Existing VPC identifier"
  type        = string
}

data "aws_vpc" "selected" {
  id = var.vpc_id
}

output "vpc_cidr" {
  value = data.aws_vpc.selected.cidr_block
}
```

Supply the variable through a Terraform variable file:

```hcl
vpc_id = "vpc-0123456789abcdef0"
```

This allows different environments to use different existing VPCs without changing the data source definition.

# 🗁 Data Sources with Locals

Locals can simplify expressions that use retrieved information.

Example:

```hcl
data "aws_availability_zones" "available" {
  state = "available"
}

locals {
  selected_zone = data.aws_availability_zones.available.names[0]
}

output "selected_zone" {
  value = local.selected_zone
}
```

Locals are useful for transforming or organizing data source attributes before using them elsewhere.

# 🗁 Multiple Data Sources

A configuration can contain multiple data sources.

Example:

```hcl
data "aws_region" "current" {}

data "aws_caller_identity" "current" {}

data "aws_availability_zones" "available" {
  state = "available"
}

output "region" {
  value = data.aws_region.current.name
}

output "account_id" {
  value = data.aws_caller_identity.current.account_id
}

output "availability_zones" {
  value = data.aws_availability_zones.available.names
}
```

This configuration retrieves:

* The current AWS region
* The authenticated AWS account ID
* Available availability zones

These data sources do not create infrastructure.

# 🗁 Data Source Dependencies

Data sources can depend on resources or other configuration values.

Example:

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

data "aws_subnets" "existing" {
  filter {
    name   = "vpc-id"
    values = [aws_vpc.main.id]
  }

  depends_on = [
    aws_vpc.main
  ]
}
```

The VPC reference creates an implicit dependency.

The explicit `depends_on` is generally unnecessary in this example because the filter already references the VPC resource.

Use explicit dependencies only when the dependency cannot be expressed through normal references.

# 🗁 Data Source Lifecycle and Refresh

Terraform retrieves data source information during its execution workflow.

Data sources do not have resource lifecycle operations such as create, update, or destroy.

Their values can change when the external infrastructure changes.

For example:

1. Terraform reads the existing VPC.
2. The provider returns its current attributes.
3. Terraform uses those attributes during planning.
4. A later execution may retrieve different values if the VPC changes.

Data sources should therefore be treated as external inputs whose values may change between runs.

# 🗁 Data Sources and State

Terraform stores information about evaluated data sources in its state.

This helps Terraform track the configuration and values associated with the data source.

However, a data source does not mean Terraform owns or manages the external object.

The state records the lookup information; the external resource remains managed according to its actual ownership and configuration.

# 🗁 Common Data Source Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Object not found | Incorrect identifier or filter | Verify the lookup criteria |
| Multiple objects returned | Lookup is too broad | Add more specific filters |
| Permission denied | Insufficient API permissions | Review provider credentials and IAM permissions |
| Unknown data source | Incorrect data source type | Check provider documentation |
| Value unknown during planning | Input depends on an uncreated resource | Review dependencies and execution timing |
| Stale assumptions | External infrastructure changed | Re-evaluate the data source during planning |

# 🗁 Best Practices

* Use data sources to retrieve infrastructure managed elsewhere.
* Prefer specific identifiers or filters.
* Avoid ambiguous lookups.
* Use variables for environment-specific identifiers.
* Reuse data source attributes instead of hardcoding values.
* Understand when data source reads are deferred until apply.
* Ensure the provider has sufficient read permissions.
* Avoid assuming that retrieved objects are managed by the current Terraform configuration.
* Review changes to externally managed infrastructure during planning.

# 🗁 Quick Reference

| Syntax | Purpose |
|---|---|
| `data "TYPE" "NAME" {}` | Declare a data source |
| `data.TYPE.NAME.ATTRIBUTE` | Access a retrieved attribute |
| `var.name` | Use a variable in a lookup |
| `local.name` | Use a local value |
| `depends_on` | Declare an explicit dependency |
| `terraform plan` | Evaluate and inspect proposed changes |

# 🗁 Summary

Terraform data sources retrieve information about existing infrastructure and external systems without managing their lifecycle.

They allow configurations to discover infrastructure dynamically, reuse existing resources, and reduce hardcoded values.

Understanding data source declarations, filtering, references, dependencies, and execution timing is important when building modular and reusable infrastructure configurations.

This completes the Terraform basics section. The next section introduces Terraform configuration through variables, locals, outputs, expressions, and functions.
