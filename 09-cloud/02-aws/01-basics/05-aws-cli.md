# AWS Command Line Interface (AWS CLI)

The AWS Command Line Interface (AWS CLI) is a unified command-line tool for managing Amazon Web Services resources.

It allows developers, system administrators, DevOps engineers, and cloud architects to interact with AWS services directly from a terminal.

Instead of navigating through the AWS Management Console, users can execute commands to create, configure, inspect, automate, and delete AWS resources.

AWS CLI is particularly useful for infrastructure automation, deployment pipelines, operational scripting, troubleshooting, and repetitive administrative tasks.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What AWS CLI is and how it works.
* How to install AWS CLI.
* How to configure AWS credentials and default settings.
* How AWS CLI profiles work.
* How to execute AWS service commands.
* How to use command options and filters.
* How to format and process command output.
* How to automate AWS operations using shell scripts.
* How to manage AWS credentials securely.

# 🗁 What Is AWS CLI?

AWS CLI is an open-source command-line interface that provides access to AWS services through a consistent command structure.

It communicates with AWS service APIs using the credentials and configuration associated with the active CLI identity.

For example, instead of opening the EC2 dashboard to list virtual machines, you can execute:

```bash
aws ec2 describe-instances
```

Instead of opening the S3 dashboard to list buckets, execute:

```bash
aws s3 ls
```

AWS CLI supports a large number of AWS services.

Commonly managed services include:

* Amazon EC2.
* Amazon S3.
* Amazon RDS.
* AWS IAM.
* Amazon VPC.
* AWS Lambda.
* Amazon CloudWatch.
* AWS CloudFormation.

# 🗁 How AWS CLI Works

AWS CLI receives commands from the terminal, interprets the requested operation, and communicates with the corresponding AWS service API.

```mermaid
flowchart TD
    U["User"] --> T["Terminal"]
    T --> CLI["AWS CLI"]
    CLI --> C["Credentials and Configuration"]
    CLI --> API["AWS Service API"]
    API --> S["AWS Service"]
    S --> R["AWS Resources"]
    R --> O["Command Response"]
    O --> T
```

The execution process:

1. The user executes an AWS CLI command.
2. AWS CLI identifies the requested service and operation.
3. CLI loads the relevant configuration and credentials.
4. The request is signed and sent to the AWS service API.
5. AWS validates the request and permissions.
6. The service performs the requested operation.
7. AWS CLI displays the response.

# 🗁 AWS CLI Versions

AWS CLI has two major versions.

| Version | Description |
|---|---|
| AWS CLI v1 | Earlier version with legacy architecture and installation methods |
| AWS CLI v2 | Current major version with improved installation, configuration, and feature support |

For new projects, use AWS CLI v2 unless a specific compatibility requirement requires another version.

# 🗁 Installing AWS CLI

AWS CLI v2 supports Linux, macOS, and Windows.

Always use the official AWS installation instructions for the latest supported package.

Official installation documentation:

<https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html>

# 🗁 Installing AWS CLI on Linux

AWS provides a downloadable installer for Linux.

For supported Linux distributions using the x86_64 architecture:

**Step 1: Download the installer**

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" \
  -o "awscliv2.zip"
```

**Step 2: Install unzip if necessary**

For Ubuntu and Debian:

```bash
sudo apt update
sudo apt install unzip -y
```

**Step 3: Extract the installer**

```bash
unzip awscliv2.zip
```

**Step 4: Run the installer**

```bash
sudo ./aws/install
```

**Step 5: Verify installation**

```bash
aws --version
```

Example output:

```text
aws-cli/2.x.x Python/3.x.x Linux/x86_64
```

The actual version information depends on the installed release and operating system.

# 🗁 Installing AWS CLI on Linux ARM64

For supported ARM64 systems, use the ARM64 installer.

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-aarch64.zip" \
  -o "awscliv2.zip"
```

Extract and install:

```bash
unzip awscliv2.zip
sudo ./aws/install
```

Verify:

```bash
aws --version
```

# 🗁 Installing AWS CLI on Ubuntu Using Package Managers

Some Linux distributions provide AWS CLI packages through their package repositories.

For example:

```bash
sudo apt update
sudo apt install awscli -y
```

However, repository versions may not always match the latest AWS CLI v2 release.

For a predictable AWS CLI v2 installation, use the official AWS installer.

# 🗁 Installing AWS CLI on Windows

AWS provides an MSI installer for Windows.

Installation process:

1. Open the official AWS CLI installation documentation.
2. Download the Windows MSI installer.
3. Run the installer.
4. Follow the installation wizard.
5. Open PowerShell or Command Prompt.
6. Verify the installation.

```powershell
aws --version
```

Example output:

```text
aws-cli/2.x.x Python/3.x.x Windows/11 exe/AMD64
```

# 🗁 Installing AWS CLI on macOS

AWS CLI v2 provides a macOS installer.

You can also install it through Homebrew:

```bash
brew install awscli
```

Verify:

```bash
aws --version
```

# 🗁 Verify AWS CLI Installation

After installation, check the CLI version:

```bash
aws --version
```

Display general command help:

```bash
aws help
```

Display service-specific help:

```bash
aws ec2 help
```

Display operation-specific help:

```bash
aws ec2 describe-instances help
```

Help commands provide information about supported operations, parameters, and output.

# 🗁 AWS CLI Command Structure

AWS CLI uses a hierarchical command structure.

General syntax:

```bash
aws <service> <operation> [options]
```

Components:

| Component | Description |
|---|---|
| `aws` | CLI executable |
| `service` | AWS service name |
| `operation` | Requested service operation |
| `options` | Optional parameters and configuration |

Examples:

```bash
aws s3 ls
```

```bash
aws ec2 describe-instances
```

```bash
aws iam list-users
```

```bash
aws lambda list-functions
```

# 🗁 AWS CLI Configuration

Before using most AWS services, configure an authentication method and the relevant CLI settings.

The traditional configuration command is:

```bash
aws configure
```

It prompts for:

* AWS Access Key ID.
* AWS Secret Access Key.
* Default Region.
* Default output format.

Example:

```text
AWS Access Key ID [None]: YOUR_ACCESS_KEY
AWS Secret Access Key [None]: YOUR_SECRET_KEY
Default region name [None]: ap-southeast-1
Default output format [None]: json
```

The credentials and configuration are generally stored in:

```text
~/.aws/credentials
~/.aws/config
```

On Windows, the corresponding directory is:

```text
%USERPROFILE%\.aws\
```

The credentials file contains sensitive authentication material and must be protected.

# 🗁 AWS CLI Configuration Files

AWS CLI uses separate files for credentials and general configuration.

**Credentials file**

Example:

```ini
[default]
aws_access_key_id = EXAMPLEACCESSKEY
aws_secret_access_key = EXAMPLESECRETKEY
```

**Configuration file**

Example:

```ini
[default]
region = ap-southeast-1
output = json
```

The examples use placeholder credentials. Never store actual credentials in documentation, source code, or public repositories.

# 🗁 Understanding AWS CLI Profiles

Profiles allow you to maintain multiple AWS CLI configurations.

For example, a developer may work with:

* Development account.
* Testing account.
* Staging account.
* Production account.

Each profile can contain its own authentication configuration, Region, and output format.

Create a profile:

```bash
aws configure --profile development
```

Create another profile:

```bash
aws configure --profile production
```

List configured profiles:

```bash
aws configure list-profiles
```

Use a specific profile:

```bash
aws ec2 describe-instances \
  --profile development
```

# 🗁 AWS CLI Profile Configuration

Example credentials file:

```ini
[default]
aws_access_key_id = DEFAULT_ACCESS_KEY
aws_secret_access_key = DEFAULT_SECRET_KEY

[development]
aws_access_key_id = DEVELOPMENT_ACCESS_KEY
aws_secret_access_key = DEVELOPMENT_SECRET_KEY

[production]
aws_access_key_id = PRODUCTION_ACCESS_KEY
aws_secret_access_key = PRODUCTION_SECRET_KEY
```

Example configuration file:

```ini
[default]
region = ap-southeast-1
output = json

[profile development]
region = ap-southeast-1
output = json

[profile production]
region = ap-south-1
output = table
```

This illustrates profile organization. For production environments, prefer role-based access and temporary credentials rather than persistent access keys.

# 🗁 AWS CLI Environment Variables

AWS CLI supports environment variables for configuring credentials and behavior.

Common variables:

| Variable | Purpose |
|---|---|
| `AWS_ACCESS_KEY_ID` | Access key identifier |
| `AWS_SECRET_ACCESS_KEY` | Secret access key |
| `AWS_SESSION_TOKEN` | Temporary session token |
| `AWS_DEFAULT_REGION` | Default Region |
| `AWS_PROFILE` | Default named profile |
| `AWS_CONFIG_FILE` | Alternative configuration file |
| `AWS_SHARED_CREDENTIALS_FILE` | Alternative credentials file |
| `AWS_PAGER` | Controls automatic output paging |

Example:

```bash
export AWS_DEFAULT_REGION=ap-southeast-1
export AWS_PROFILE=development
```

To disable the CLI output pager for the current shell:

```bash
export AWS_PAGER=""
```

Environment variables can override corresponding values from configuration files.

# 🗁 Understanding AWS CLI Authentication

AWS CLI supports several authentication mechanisms.

**Static credentials**

Access key and secret access key pairs can be configured locally.

**Temporary credentials**

Temporary credentials contain an access key, secret access key, and session token.

They expire after a defined period.

**IAM roles**

Applications and workloads can obtain temporary credentials by assuming IAM roles or using an attached role.

**IAM Identity Center**

AWS CLI can authenticate through IAM Identity Center using a configured SSO profile.

**Web identity federation**

Workloads can obtain temporary credentials through supported identity federation mechanisms.

For human users and production workloads, prefer temporary credentials and role-based access.

# 🗁 Configure AWS IAM Identity Center Authentication

IAM Identity Center allows users to access AWS accounts through centrally managed identities.

A typical configuration begins with:

```bash
aws configure sso
```

The interactive process requests information such as:

* SSO session name.
* Start URL.
* SSO Region.
* AWS account.
* Permission set.
* Default CLI Region.
* Output format.

After configuration, authenticate:

```bash
aws sso login --profile development
```

Verify the identity:

```bash
aws sts get-caller-identity \
  --profile development
```

The command returns information about the active authenticated principal.

# 🗁 Verify AWS CLI Authentication

Use the AWS Security Token Service operation:

```bash
aws sts get-caller-identity
```

Example response:

```json
{
  "UserId": "AIDAEXAMPLEUSER",
  "Account": "123456789012",
  "Arn": "arn:aws:iam::123456789012:user/developer"
}
```

This helps verify:

* Which AWS identity is active.
* Which AWS account is being accessed.
* Which principal ARN is associated with the credentials.

For a named profile:

```bash
aws sts get-caller-identity \
  --profile development
```

# 🗁 Common AWS CLI Commands

**List S3 buckets**

```bash
aws s3 ls
```

**List EC2 instances**

```bash
aws ec2 describe-instances
```

**List IAM users**

```bash
aws iam list-users
```

**List Lambda functions**

```bash
aws lambda list-functions
```

**List RDS database instances**

```bash
aws rds describe-db-instances
```

**List VPCs**

```bash
aws ec2 describe-vpcs
```

**List subnets**

```bash
aws ec2 describe-subnets
```

These commands require appropriate permissions for the requested operations.

# 🗁 Working with Amazon S3

AWS CLI provides both high-level S3 commands and low-level service API commands.

**List buckets**

```bash
aws s3 ls
```

**Create a bucket**

```bash
aws s3 mb s3://hands-on-notes-example-bucket
```

Bucket names must be globally unique within the relevant AWS partition.

**List objects**

```bash
aws s3 ls s3://hands-on-notes-example-bucket
```

**Upload a file**

```bash
aws s3 cp notes.txt \
  s3://hands-on-notes-example-bucket/
```

**Download a file**

```bash
aws s3 cp \
  s3://hands-on-notes-example-bucket/notes.txt \
  ./notes.txt
```

**Synchronize a directory**

```bash
aws s3 sync ./documents \
  s3://hands-on-notes-example-bucket/documents/
```

The `sync` command compares source and destination contents and transfers files as needed.

# 🗁 Working with Amazon EC2

**List instances**

```bash
aws ec2 describe-instances
```

**List instances in a specific Region**

```bash
aws ec2 describe-instances \
  --region ap-southeast-1
```

**Start an instance**

```bash
aws ec2 start-instances \
  --instance-ids i-0123456789abcdef0
```

**Stop an instance**

```bash
aws ec2 stop-instances \
  --instance-ids i-0123456789abcdef0
```

**Terminate an instance**

```bash
aws ec2 terminate-instances \
  --instance-ids i-0123456789abcdef0
```

Starting, stopping, and terminating instances are state-changing operations. Verify the target account, Region, and resource ID before executing them.

# 🗁 AWS CLI Output Formats

AWS CLI supports several output formats.

| Format | Description |
|---|---|
| `json` | Structured JSON output |
| `yaml` | YAML representation |
| `yaml-stream` | YAML output streamed as separate documents |
| `text` | Tab-delimited text |
| `table` | Human-readable table |

Set the output format for a command:

```bash
aws ec2 describe-instances \
  --output json
```

Table output:

```bash
aws ec2 describe-instances \
  --output table
```

Text output:

```bash
aws ec2 describe-instances \
  --output text
```

JSON is particularly useful for scripting and integration with other tools.

# 🗁 Filtering AWS CLI Output

AWS CLI supports server-side filtering and client-side querying.

**Server-side filtering**

Use service-specific filters to reduce the amount of data returned by the service.

Example:

```bash
aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running"
```

This asks EC2 to return instances matching the specified state filter.

**Client-side querying**

Use the `--query` option to select fields from the response.

Example:

```bash
aws ec2 describe-instances \
  --query "Reservations[*].Instances[*].[InstanceId,State.Name,InstanceType]" \
  --output table
```

This selects instance IDs, states, and instance types.

# 🗁 Understanding JMESPath

AWS CLI uses JMESPath expressions with the `--query` option.

JMESPath is a query language for extracting and transforming data from JSON documents.

Example response structure:

```json
{
  "Instances": [
    {
      "InstanceId": "i-0123456789abcdef0",
      "InstanceType": "t3.micro",
      "State": {
        "Name": "running"
      }
    }
  ]
}
```

Extract instance IDs:

```bash
aws ec2 describe-instances \
  --query "Reservations[*].Instances[*].InstanceId"
```

Extract only running instance IDs:

```bash
aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" \
  --query "Reservations[*].Instances[*].InstanceId"
```

Extract multiple properties:

```bash
aws ec2 describe-instances \
  --query "Reservations[*].Instances[*].[InstanceId,InstanceType,State.Name]" \
  --output table
```

JMESPath is useful when processing large AWS API responses.

# 🗁 AWS CLI Pagination

Some AWS service operations return results in multiple pages.

AWS CLI generally handles pagination automatically and retrieves additional pages when necessary.

You can control pagination behavior using options such as:

```bash
aws ec2 describe-instances \
  --max-items 10
```

The `--max-items` option limits the total number of items returned by the CLI command.

Other pagination options include:

* `--page-size`
* `--starting-token`
* `--no-paginate`

Pagination behavior depends on the service operation and its API.

# 🗁 AWS CLI Waiters

Waiters allow the CLI to repeatedly check a resource until it reaches a desired state or the waiter times out.

Example:

```bash
aws ec2 wait instance-running \
  --instance-ids i-0123456789abcdef0
```

This waits until the specified instance reaches the running state.

Another example:

```bash
aws ec2 wait instance-stopped \
  --instance-ids i-0123456789abcdef0
```

Waiters are useful in deployment scripts where subsequent operations depend on a resource reaching a particular state.

# 🗁 AWS CLI Dry Run

Some AWS operations support a `--dry-run` option.

A dry run allows users to test whether an operation would be accepted without actually performing the requested action.

Example:

```bash
aws ec2 run-instances \
  --image-id ami-0123456789abcdef0 \
  --instance-type t3.micro \
  --dry-run
```

For supported EC2 operations, AWS may return a `DryRunOperation` or `UnauthorizedOperation` response.

Dry-run support is service- and operation-specific. It is not a universal safety mechanism for every AWS command.

# 🗁 AWS CLI Debugging

When troubleshooting command failures, start by examining the error message and exit status.

Enable debug output:

```bash
aws ec2 describe-instances \
  --debug
```

Debug output can contain sensitive request and authentication details. Avoid sharing unredacted debug logs.

Check the configured identity and settings:

```bash
aws configure list
```

List available profiles:

```bash
aws configure list-profiles
```

Check the AWS CLI version:

```bash
aws --version
```

Verify the active identity:

```bash
aws sts get-caller-identity
```

Common errors include:

| Error | Possible Cause |
|---|---|
| `Unable to locate credentials` | No usable credentials found |
| `AccessDenied` | Insufficient permissions |
| `ExpiredToken` | Temporary credentials have expired |
| `InvalidClientTokenId` | Invalid or unrecognized credentials |
| `SignatureDoesNotMatch` | Incorrect signing credentials or request details |
| `ResourceNotFound` | Resource does not exist in the selected context |
| `ThrottlingException` | API request rate exceeded |

# 🗁 Automating AWS CLI with Shell Scripts

AWS CLI can be integrated into Bash scripts to automate infrastructure operations.

Example: Display the current AWS identity.

```bash
#!/usr/bin/env bash

set -euo pipefail

echo "Checking AWS identity..."

aws sts get-caller-identity

echo "Identity check completed."
```

Example: List running EC2 instances.

```bash
#!/usr/bin/env bash

set -euo pipefail

REGION="ap-southeast-1"

echo "Running EC2 instances in ${REGION}"

aws ec2 describe-instances \
  --region "$REGION" \
  --filters "Name=instance-state-name,Values=running" \
  --query "Reservations[*].Instances[*].[InstanceId,InstanceType]" \
  --output table
```

Example: List S3 buckets.

```bash
#!/usr/bin/env bash

set -euo pipefail

echo "Available S3 buckets:"

aws s3 ls
```

The `set -euo pipefail` configuration helps scripts fail when commands return errors, unset variables are referenced, or pipeline commands fail.

# 🗁 AWS CLI in CI/CD Pipelines

AWS CLI is commonly used in automated build and deployment workflows.

Typical operations include:

* Uploading build artifacts to S3.
* Deploying application packages.
* Updating infrastructure.
* Publishing container images.
* Invalidating CloudFront caches.
* Retrieving deployment information.
* Managing environment configuration.

Example deployment workflow:

```mermaid
flowchart TD
    A["Code Commit"] --> B["CI/CD Pipeline"]
    B --> C["Build Application"]
    C --> D["Run Tests"]
    D --> E["Configure AWS Credentials"]
    E --> F["Execute AWS CLI Commands"]
    F --> G["Deploy Application"]
    G --> H["Verify Deployment"]
```

In CI/CD environments, prefer short-lived credentials through supported federation mechanisms such as OIDC-based role assumption.

Avoid embedding permanent access keys in pipeline configuration.

# 🗁 AWS CLI Security Best Practices

* Prefer IAM roles and temporary credentials.
* Use IAM Identity Center for workforce authentication where appropriate.
* Apply least-privilege permissions.
* Avoid hardcoding credentials in shell scripts.
* Never commit AWS credentials to Git repositories.
* Protect the `.aws` configuration directory.
* Use separate profiles or roles for different environments.
* Verify the active account before executing destructive commands.
* Use explicit Regions for automation.
* Avoid sharing unredacted debug output.
* Rotate or revoke exposed credentials promptly.
* Audit relevant activity through AWS CloudTrail.

# 🗁 Common AWS CLI Mistakes

**Using the wrong Region**

A resource may exist but remain invisible because the command targets another Region.

**Using the wrong profile**

A command may execute against an unintended AWS account.

**Missing permissions**

The active identity may not have permission to perform the requested operation.

**Incorrect JMESPath expressions**

A query may return empty results or unexpected output because the expression does not match the response structure.

**Ignoring pagination**

Scripts that use limited pagination options may process only part of a resource collection.

**Using expired temporary credentials**

An expired session must be refreshed or reauthenticated.

**Assuming every operation supports dry-run**

Dry-run behavior is not supported by all AWS services and operations.

# 🗁 Practical Exercises

**Exercise: Install AWS CLI**

1. Install AWS CLI v2 on your operating system.
2. Verify the installed version.
3. Open the CLI help documentation.
4. Inspect the available AWS service commands.

Execute:

```bash
aws --version
aws help
```

**Exercise: Configure Authentication**

Configure an appropriate authentication method.

For IAM Identity Center:

```bash
aws configure sso
aws sso login --profile development
```

Verify the identity:

```bash
aws sts get-caller-identity \
  --profile development
```

**Exercise: Explore AWS Resources**

Execute the following commands if your identity has the required permissions:

```bash
aws ec2 describe-vpcs
aws ec2 describe-subnets
aws ec2 describe-instances
aws s3 ls
aws iam list-users
```

**Exercise: Practice Profiles**

1. Configure a development profile.
2. Configure a separate profile for another authorized account or role.
3. List available profiles.
4. Execute an identity check using each profile.
5. Compare the returned account IDs.

```bash
aws configure list-profiles

aws sts get-caller-identity \
  --profile development
```

**Exercise: Practice Filtering**

List running EC2 instances:

```bash
aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" \
  --output table
```

**Exercise: Practice Automation**

Create a Bash script that:

1. Checks the AWS identity.
2. Displays the configured Region.
3. Lists running EC2 instances.
4. Lists available S3 buckets.
5. Stops execution if a command fails.

# 🗁 Key Takeaways

* AWS CLI is a command-line interface for managing AWS services.
* AWS CLI v2 is the recommended major version for new installations.
* CLI commands follow a service-operation-options structure.
* Credentials and configuration determine how commands authenticate and execute.
* Profiles support multiple AWS account configurations.
* IAM Identity Center supports centralized workforce authentication.
* JMESPath provides powerful JSON filtering and querying.
* Waiters and pagination help manage asynchronous and large-scale operations.
* AWS CLI is widely used in scripting, automation, and CI/CD.
* Secure authentication and least-privilege permissions are essential.

# 🗁 Further Learning

* [AWS CLI Official Documentation](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)
* [AWS CLI Installation](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
* [AWS CLI Configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html)
* [AWS CLI Command Reference](https://docs.aws.amazon.com/cli/latest/)
* [AWS CLI Named Profiles](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-profiles.html)
* [AWS CLI SSO Configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)
* [JMESPath Documentation](https://jmespath.org/)
