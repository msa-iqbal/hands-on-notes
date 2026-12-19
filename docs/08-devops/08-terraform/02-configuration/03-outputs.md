# Terraform Outputs

Terraform outputs expose selected values from your configuration after Terraform evaluates the infrastructure. They provide a structured way to retrieve resource attributes, share information between modules, and integrate Terraform with external automation.

# 🗁 What Are Outputs?

An output is a named value declared using an `output` block.

Outputs are commonly used to expose:

* Public IP addresses of virtual machines.
* DNS names and URLs of deployed services.
* Database connection endpoints.
* Resource identifiers.
* Values returned by child modules.
* Information required by deployment scripts and CI/CD pipelines.

Basic syntax:

```hcl
output "output_name" {
  description = "Description of the output"
  value       = expression
}
```

Example:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}

output "instance_id" {
  description = "ID of the web server"
  value       = aws_instance.web.id
}

output "public_ip" {
  description = "Public IP address of the web server"
  value       = aws_instance.web.public_ip
}
```

Terraform evaluates the expressions and makes the resulting values available as outputs.

# 🗁 Output Block Arguments

An output block supports several arguments.

| Argument | Description |
|---|---|
| `value` | Required expression whose result becomes the output. |
| `description` | Documents the purpose of the output. |
| `sensitive` | Marks the output as sensitive in normal CLI presentation. |
| `depends_on` | Explicitly declares dependencies when implicit dependencies are insufficient. |
| `precondition` | Defines conditions that must be satisfied before the output is evaluated. |

Example:

```hcl
output "database_endpoint" {
  description = "Database connection endpoint"
  value       = aws_db_instance.database.endpoint
  sensitive   = false
}
```

The `value` argument is mandatory. The other arguments are optional.

# 🗁 Outputting Different Data Types

Outputs can expose strings, numbers, booleans, lists, maps, objects, and other Terraform values.

**String output:**

```hcl
output "server_name" {
  value = "production-web-server"
}
```

**Number output:**

```hcl
output "server_count" {
  value = 3
}
```

**Boolean output:**

```hcl
output "deployment_enabled" {
  value = true
}
```

**List output:**

```hcl
output "availability_zones" {
  value = [
    "us-east-1a",
    "us-east-1b",
    "us-east-1c"
  ]
}
```

**Map output:**

```hcl
output "environment_tags" {
  value = {
    Environment = "production"
    Project     = "web-platform"
    ManagedBy   = "terraform"
  }
}
```

**Object output:**

```hcl
output "server_information" {
  value = {
    id         = aws_instance.web.id
    public_ip  = aws_instance.web.public_ip
    private_ip = aws_instance.web.private_ip
  }
}
```

# 🗁 Accessing Resource Attributes

Outputs frequently reference resource attributes.

Terraform uses the following reference structure:

```hcl
resource_type.resource_name.attribute
```

Example:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}

output "instance_details" {
  value = {
    id         = aws_instance.web.id
    public_ip  = aws_instance.web.public_ip
    private_ip = aws_instance.web.private_ip
    arn        = aws_instance.web.arn
  }
}
```

Terraform automatically understands the dependency between the output and the referenced resource.

# 🗁 Displaying Outputs

After applying a configuration, Terraform displays root-module outputs.

```bash
terraform apply
```

Example output:

```text
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

Outputs:

instance_id = "i-0123456789abcdef0"
public_ip   = "203.0.113.10"
```

You can retrieve outputs independently using the `terraform output` command.

**Display all outputs:**

```bash
terraform output
```

**Display a specific output:**

```bash
terraform output public_ip
```

**Display an output as JSON:**

```bash
terraform output -json
```

**Display a specific output as JSON:**

```bash
terraform output -json instance_details
```

**Display a sensitive output:**

```bash
terraform output -raw database_password
```

The `-raw` option is useful for retrieving primitive string, number, and boolean values without Terraform's formatted representation. The `-json` option is useful when consuming structured output from automation.

# 🗁 Sensitive Outputs

Outputs may contain credentials, tokens, passwords, private endpoints, or other confidential information.

Use `sensitive = true` to prevent Terraform from displaying the value in ordinary CLI output.

```hcl
variable "database_password" {
  type      = string
  sensitive = true
}

output "database_password" {
  description = "Database administrator password"
  value       = var.database_password
  sensitive   = true
}
```

Terraform redacts sensitive values in normal output:

```text
database_password = <sensitive>
```

Important security considerations:

* Sensitive outputs are still stored in Terraform state.
* Marking an output sensitive does not encrypt or remove its underlying value from state.
* Users with access to the state may be able to retrieve sensitive information.
* Commands such as `terraform output -raw` and `terraform output -json` can reveal sensitive values.
* Protect state files and restrict access to state backends.

Sensitivity is a display and propagation mechanism, not a replacement for secure secret storage.

# 🗁 Output Dependencies

Terraform automatically infers dependencies when an output references a resource.

Example:

```hcl
output "web_server_ip" {
  value = aws_instance.web.public_ip
}
```

Here, Terraform knows that the output depends on `aws_instance.web`.

Sometimes an output depends on an operation or resource that is not directly referenced by its value. In such cases, use `depends_on`.

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}

resource "aws_security_group" "web" {
  name = "web-security-group"
}

output "web_server_ip" {
  value = aws_instance.web.public_ip

  depends_on = [
    aws_security_group.web
  ]
}
```

This explicitly requires the security group dependency to be satisfied before Terraform evaluates the output.

Use explicit dependencies only when Terraform cannot infer the required relationship.

# 🗁 Output Preconditions

Output preconditions validate assumptions about an output value.

They are useful for checking whether a value satisfies an expected condition.

```hcl
output "public_ip" {
  value = aws_instance.web.public_ip

  precondition {
    condition     = aws_instance.web.public_ip != ""
    error_message = "The web server must have a public IP address."
  }
}
```

If the condition is false, Terraform reports the supplied error message instead of successfully producing the output.

Preconditions are useful for enforcing configuration expectations and detecting invalid deployment results.

# 🗁 Outputs in Modules

Terraform modules can define outputs to expose selected values to their callers.

A child module might contain:

```hcl
# modules/web-server/outputs.tf

output "instance_id" {
  value = aws_instance.web.id
}

output "public_ip" {
  value = aws_instance.web.public_ip
}
```

The root module can access these outputs through the module reference:

```hcl
module "web_server" {
  source = "./modules/web-server"
}

output "web_server_id" {
  value = module.web_server.instance_id
}

output "web_server_ip" {
  value = module.web_server.public_ip
}
```

The general syntax is:

```hcl
module.module_name.output_name
```

Module outputs create an explicit interface between modules. A caller can access only values that the child module exposes through its output blocks.

# 🗁 Outputs and Root Modules

Terraform distinguishes between root-module outputs and child-module outputs.

| Output location | Purpose |
|---|---|
| Root module | Exposes values to users, CLI commands, and automation. |
| Child module | Exposes values to the parent module. |

Only root-module outputs are directly displayed by commands such as:

```bash
terraform output
```

Child-module outputs must be referenced by the parent module if they need to become root-module outputs.

# 🗁 Outputs in CI/CD Pipelines

Terraform outputs can provide deployment information to automation systems.

Example:

```hcl
output "application_url" {
  value = "https://${aws_instance.web.public_dns}"
}
```

A shell script can retrieve the value:

```bash
APP_URL=$(terraform output -raw application_url)

echo "Application deployed at: $APP_URL"
```

JSON output is useful when automation needs to process multiple values:

```bash
terraform output -json > outputs.json
```

For structured automation, tools such as `jq` can extract individual values:

```bash
terraform output -json | jq -r '.application_url.value'
```

When integrating outputs into pipelines:

* Prefer structured JSON for complex values.
* Use `-raw` for simple primitive values.
* Avoid printing credentials into pipeline logs.
* Restrict access to Terraform state and pipeline artifacts.
* Treat output values as untrusted input when passing them into shell commands.

# 🗁 Output File Organization

Terraform does not require a particular filename for output declarations. However, the conventional filename is `outputs.tf`.

A typical project structure:

```text
terraform-project/
├── main.tf
├── variables.tf
├── locals.tf
├── outputs.tf
├── providers.tf
└── terraform.tfvars
```

Keeping outputs in `outputs.tf` makes the configuration easier to understand and maintain.

# 🗁 Complete Example

The following example combines resources, variables, locals, and outputs.

**variables.tf**

```hcl
variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "development"
}
```

**locals.tf**

```hcl
locals {
  common_tags = {
    Environment = var.environment
    ManagedBy   = "terraform"
  }
}
```

**main.tf**

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = var.instance_type

  tags = merge(local.common_tags, {
    Name = "web-server"
  })
}
```

**outputs.tf**

```hcl
output "instance_id" {
  description = "EC2 instance identifier"
  value       = aws_instance.web.id
}

output "public_ip" {
  description = "Public IP address"
  value       = aws_instance.web.public_ip
}

output "instance_summary" {
  description = "Summary of the deployed instance"

  value = {
    id          = aws_instance.web.id
    public_ip   = aws_instance.web.public_ip
    environment = var.environment
    instance    = var.instance_type
  }
}
```

Initialize, validate, plan, and apply:

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
```

Retrieve the resulting information:

```bash
terraform output
terraform output instance_id
terraform output -json instance_summary
```

# 🗁 Common Mistakes

**Forgetting the `value` argument**

Incorrect:

```hcl
output "instance_id" {
  description = "Instance ID"
}
```

Correct:

```hcl
output "instance_id" {
  description = "Instance ID"
  value       = aws_instance.web.id
}
```

**Trying to access an undeclared child-module output**

Incorrect:

```hcl
output "database_password" {
  value = module.database.password
}
```

This fails if the database module does not declare an output named `password`.

**Assuming sensitive outputs are absent from state**

Sensitive outputs remain part of Terraform state and must be protected accordingly.

**Expecting child-module outputs to appear automatically**

Only root-module outputs are directly exposed by the root `terraform output` command.

**Using `-raw` for complex values**

Use `-json` when retrieving lists, maps, objects, or other structured output values.

# 🗁 Best Practices

* Define root-module outputs in `outputs.tf`.
* Give outputs descriptive and consistent names.
* Add descriptions to outputs that form a module interface.
* Expose only the information that callers actually need.
* Mark confidential outputs as sensitive.
* Protect Terraform state because it may contain sensitive values.
* Use structured JSON output for automation involving complex data.
* Keep child-module outputs minimal and intentional.
* Use output preconditions when deployment results must satisfy specific requirements.
* Avoid exposing unnecessary internal infrastructure details.

# 🗁 Summary

Terraform outputs expose useful information from infrastructure configurations.

The key concepts are:

* `output` blocks define named output values.
* `value` specifies the expression to expose.
* `terraform output` retrieves root-module outputs.
* `sensitive = true` redacts values from normal CLI presentation.
* Child modules expose values through module outputs.
* `depends_on` declares explicit output dependencies.
* `precondition` validates output requirements.
* Outputs support integration with scripts and CI/CD pipelines.
