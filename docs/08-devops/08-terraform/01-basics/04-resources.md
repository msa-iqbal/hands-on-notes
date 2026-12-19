# Terraform Resources

Terraform resources are the fundamental building blocks of infrastructure as code.

A resource represents an infrastructure object that Terraform manages through a provider.

Examples include:

* Virtual machines
* Virtual networks
* Storage buckets
* Databases
* DNS records
* Load balancers
* Kubernetes deployments
* Firewall rules
* Cloud security groups

Resources describe the desired infrastructure state. Terraform compares that desired state with the existing state and determines which operations are required.

# 🗁 Resource Block Structure

A resource block follows this general structure:

```hcl
resource "<RESOURCE_TYPE>" "<RESOURCE_NAME>" {
  argument = value
}
```

Example:

```hcl
resource "aws_s3_bucket" "application" {
  bucket = "my-application-storage"
}
```

The resource block contains two identifiers:

| Element | Description |
|---|---|
| `resource` | Terraform resource block keyword |
| `aws_s3_bucket` | Resource type |
| `application` | Local resource name |
| `bucket` | Resource argument |

The complete Terraform resource address is:

```text
aws_s3_bucket.application
```

The resource type identifies the provider-managed object, while the local name identifies that object within the Terraform module.

# 🗁 Resource Naming

Resource names must be unique for a given resource type within the same module.

Example:

```hcl
resource "aws_s3_bucket" "frontend" {
  bucket = "company-frontend-storage"
}

resource "aws_s3_bucket" "backend" {
  bucket = "company-backend-storage"
}
```

Both resources have the same type but different local names.

Resource names should communicate their purpose.

Good examples:

```hcl
resource "aws_instance" "web_server" {}
resource "aws_instance" "database_server" {}
resource "aws_s3_bucket" "application_logs" {}
```

Avoid vague names such as:

```hcl
resource "aws_instance" "item1" {}
resource "aws_instance" "test2" {}
```

# 🗁 Resource Arguments

Arguments configure the properties of a resource.

For example:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  tags = {
    Name        = "web-server"
    Environment = "development"
  }
}
```

Common argument types include:

* Strings
* Numbers
* Booleans
* Lists
* Maps
* Objects
* Provider-specific nested blocks

The available arguments depend on the resource schema defined by its provider.

Always consult the documentation for the specific provider resource being used.

# 🗁 Resource Dependencies

Terraform resources can depend on other resources.

Terraform uses dependency information to determine the correct execution order.

There are two primary dependency types:

* Implicit dependencies
* Explicit dependencies

# 🗁 Implicit Dependencies

An implicit dependency occurs when one resource references an attribute of another resource.

Example:

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

The subnet references:

```hcl
aws_vpc.main.id
```

Terraform automatically understands that the VPC must exist before creating the subnet.

# 🗁 Explicit Dependencies

Sometimes a resource depends on another resource even when it does not directly reference its attributes.

Use `depends_on` to declare this relationship.

Example:

```hcl
resource "aws_iam_role" "application" {
  name = "application-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"

    Statement = [{
      Effect = "Allow"

      Principal = {
        Service = "ec2.amazonaws.com"
      }

      Action = "sts:AssumeRole"
    }]
  })
}

resource "aws_instance" "application" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  depends_on = [
    aws_iam_role.application
  ]
}
```

This declares an explicit dependency.

Use `depends_on` only when Terraform cannot infer the dependency through normal references.

# 🗁 Resource References

Terraform resources can reference attributes exposed by other resources.

General syntax:

```hcl
<RESOURCE_TYPE>.<RESOURCE_NAME>.<ATTRIBUTE>
```

Example:

```hcl
aws_instance.web.id
aws_instance.web.public_ip
aws_vpc.main.id
```

Example configuration:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}

output "web_instance_id" {
  value = aws_instance.web.id
}
```

Terraform evaluates resource references during planning and application.

Some attributes are unknown until the resource is created.

# 🗁 Resource Meta-Arguments

Terraform provides special resource meta-arguments that control how resources are managed.

Important meta-arguments include:

* `depends_on`
* `count`
* `for_each`
* `provider`
* `lifecycle`

These are Terraform language features rather than provider-specific resource arguments.

# 🗁 Count Meta-Argument

The `count` meta-argument creates multiple instances of a resource.

Example:

```hcl
resource "aws_instance" "web" {
  count = 3

  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}
```

Terraform creates three instances.

Their addresses are:

```text
aws_instance.web[0]
aws_instance.web[1]
aws_instance.web[2]
```

Access an individual instance:

```hcl
aws_instance.web[0].id
```

Access all instance IDs:

```hcl
[for instance in aws_instance.web : instance.id]
```

Use `count` when creating a collection of similar resources where index-based identity is appropriate.

# 🗁 For Each Meta-Argument

The `for_each` meta-argument creates multiple resource instances using a map or set of strings.

Example:

```hcl
resource "aws_s3_bucket" "storage" {
  for_each = toset([
    "frontend",
    "backend",
    "logs"
  ])

  bucket = "company-${each.key}-storage"
}
```

Terraform creates three resources.

Their addresses are:

```text
aws_s3_bucket.storage["frontend"]
aws_s3_bucket.storage["backend"]
aws_s3_bucket.storage["logs"]
```

For a map:

```hcl
variable "instances" {
  default = {
    frontend = "t3.micro"
    backend  = "t3.small"
    worker   = "t3.medium"
  }
}

resource "aws_instance" "application" {
  for_each = var.instances

  ami           = "ami-0123456789abcdef0"
  instance_type = each.value

  tags = {
    Name = each.key
  }
}
```

The special objects are:

| Expression | Description |
|---|---|
| `each.key` | Current map key or set element |
| `each.value` | Current map value |

Use `for_each` when instances need stable, meaningful identities.

# 🗁 Count vs For Each

| Feature | count | for_each |
|---|---|---|
| Input | Number | Map or set of strings |
| Instance identity | Numeric index | Key |
| Address example | `resource.example[0]` | `resource.example["web"]` |
| Best use | Similar interchangeable instances | Distinct named instances |
| Removal behavior | Can shift numeric indexes | Preserves identities by key |

When resource instances have distinct identities, `for_each` is generally easier to maintain.

# 🗁 Provider Meta-Argument

The `provider` meta-argument selects a particular provider configuration.

Example:

```hcl
provider "aws" {
  region = "ap-southeast-1"
}

provider "aws" {
  alias  = "us"
  region = "us-east-1"
}

resource "aws_s3_bucket" "asia" {
  bucket = "company-asia-storage"
}

resource "aws_s3_bucket" "america" {
  provider = aws.us
  bucket   = "company-america-storage"
}
```

The first resource uses the default provider configuration. The second uses the aliased configuration.

# 🗁 Lifecycle Meta-Argument

The `lifecycle` block controls how Terraform handles resource changes.

Common lifecycle rules include:

* `create_before_destroy`
* `prevent_destroy`
* `ignore_changes`
* `replace_triggered_by`

Example:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
  }
}
```

This instructs Terraform to create a replacement before destroying the existing resource when replacement is required and the provider and infrastructure support that sequence.

### 🖆 Create Before Destroy

```hcl
lifecycle {
  create_before_destroy = true
}
```

Terraform attempts to create a replacement before destroying the existing resource.

This can help reduce service interruptions.

However, it may require unique resource names or additional infrastructure capacity.

### 🖆 Prevent Destroy

```hcl
lifecycle {
  prevent_destroy = true
}
```

This prevents Terraform from planning the destruction of a resource while the lifecycle rule remains configured.

It is useful for protecting critical resources such as production databases.

Removing the resource configuration or removing the lifecycle rule changes this protection; it is not a universal deletion safeguard.

### 🖆 Ignore Changes

```hcl
lifecycle {
  ignore_changes = [
    tags
  ]
}
```

Terraform ignores changes to the specified resource attributes when planning updates.

This is useful when another system manages selected attributes.

Avoid ignoring more attributes than necessary because it can conceal configuration drift.

### 🖆 Replace Triggered By

```hcl
resource "terraform_data" "deployment" {
  input = var.application_version
}

resource "aws_instance" "application" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  lifecycle {
    replace_triggered_by = [
      terraform_data.deployment
    ]
  }
}
```

A change to the referenced resource can trigger replacement of the dependent resource.

`terraform_data` is a built-in Terraform resource that can represent lifecycle-related data without requiring an external provider.

# 🗁 Resource Lifecycle

Terraform manages resources through a lifecycle that includes creation, reading, updating, and deletion.

```mermaid
flowchart TD
    A["Terraform Configuration"] --> B["terraform plan"]
    B --> C{"Resource Exists?"}
    C -->|No| D["Create Resource"]
    C -->|Yes| E["Compare Desired State"]
    E --> F{"Changes Required?"}
    F -->|No| G["No Operation"]
    F -->|Update| H["Update Resource"]
    F -->|Replace| I["Create or Replace Resource"]
    F -->|Destroy| J["Delete Resource"]
    D --> K["Update Terraform State"]
    H --> K
    I --> K
    J --> K
```

The provider implements the platform-specific operations. Terraform Core coordinates planning, dependency ordering, and state management.

# 🗁 Resource Addressing

Every managed resource has an address.

Basic format:

```text
<RESOURCE_TYPE>.<RESOURCE_NAME>
```

Examples:

```text
aws_instance.web
aws_s3_bucket.logs
aws_vpc.main
```

For resources using `count`:

```text
aws_instance.web[0]
```

For resources using `for_each`:

```text
aws_instance.web["frontend"]
```

A resource inside a module has a module-qualified address:

```text
module.network.aws_vpc.main
```

A resource inside a module that uses `for_each` can have an address such as:

```text
module.application["frontend"].aws_instance.web
```

Resource addresses are important when inspecting state, targeting resources, importing existing infrastructure, and troubleshooting plans.

# 🗁 Resource Operations

Terraform provides several commands for working with resources.

### 🖆 Initialize

```bash
terraform init
```

Initializes the working directory and installs required providers.

### 🖆 Validate

```bash
terraform validate
```

Checks configuration syntax and internal consistency.

### 🖆 Plan

```bash
terraform plan
```

Calculates the changes required to reach the desired infrastructure state.

### 🖆 Apply

```bash
terraform apply
```

Executes the proposed infrastructure changes.

### 🖆 Destroy

```bash
terraform destroy
```

Plans and applies the destruction of managed infrastructure.

### 🖆 Show

```bash
terraform show
```

Displays the current state or a saved plan.

### 🖆 State List

```bash
terraform state list
```

Lists resource addresses tracked in the current state.

### 🖆 State Show

```bash
terraform state show aws_instance.web
```

Displays detailed state information for a particular resource.

# 🗁 Complete Resource Example

The following example defines an AWS VPC and a subnet that depends on it.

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

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "main-vpc"
  }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  map_public_ip_on_launch = true

  tags = {
    Name = "public-subnet"
  }
}

output "vpc_id" {
  value = aws_vpc.main.id
}

output "subnet_id" {
  value = aws_subnet.public.id
}
```

Execute the workflow:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

The subnet references the VPC ID, creating an implicit dependency.

The configuration creates a VPC and subnet, but a subnet is not automatically internet-accessible merely because it is named `public` or has public IP assignment enabled. Internet routing, an internet gateway, and appropriate network configuration are also required.

# 🗁 Common Resource Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Resource already exists | Object was created outside Terraform | Import it or reconcile its ownership |
| Dependency cycle | Circular resource references | Redesign dependencies |
| Unexpected replacement | Immutable argument changed | Review the plan and replacement behavior |
| Duplicate resource address | Repeated type and name | Use unique local names |
| Resource drift | External infrastructure changes | Inspect the plan and reconcile state |
| Invalid argument | Incorrect provider schema usage | Check provider documentation |
| Resource not found | Incorrect address or configuration | Verify resource type, name, and module path |

# 🗁 Best Practices

* Use meaningful resource names.
* Prefer implicit dependencies through resource references.
* Use `depends_on` only when necessary.
* Choose `for_each` for resources with meaningful identities.
* Use lifecycle rules carefully.
* Review replacement and destruction operations before applying.
* Keep sensitive values out of configuration and source control.
* Use outputs to expose useful resource attributes.
* Organize related infrastructure into reusable modules.
* Avoid unnecessary resource targeting in normal workflows.
* Protect production infrastructure with appropriate access controls and review processes.

# 🗁 Summary

Terraform resources represent the infrastructure objects managed by Terraform providers.

Resource blocks define infrastructure properties, while references establish dependencies between resources.

Meta-arguments such as `count`, `for_each`, `provider`, `depends_on`, and `lifecycle` provide additional control over resource creation and management.

Understanding resource addresses, dependencies, lifecycle behavior, and state interactions is essential for building reliable infrastructure configurations.

The next topic introduces data sources, which allow Terraform to retrieve information about existing infrastructure and external resources without managing their lifecycle.
