# Google Cloud CLI

The **Google Cloud CLI** is a collection of command-line tools used to create, configure, manage, and automate Google Cloud resources.

Its primary command-line utility is `gcloud`, which allows developers, system administrators, DevOps engineers, and cloud architects to interact with Google Cloud services directly from a terminal.

Instead of manually navigating the Google Cloud Console, users can execute commands, write scripts, automate deployments, and integrate cloud operations into CI/CD pipelines.

The Google Cloud CLI is especially useful for repeatable infrastructure management, automation, troubleshooting, and large-scale cloud administration.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand the Google Cloud CLI and its architecture.
* Install and initialize the CLI.
* Authenticate with Google Cloud.
* Configure projects, regions, and zones.
* Understand named CLI configurations.
* Manage Google Cloud resources using commands.
* Use command groups, flags, filters, and output formats.
* Manage authentication and Application Default Credentials.
* Automate cloud operations using shell scripts.
* Troubleshoot common CLI problems.

# 🗁 What Is Google Cloud CLI?

Google Cloud CLI is a set of tools for managing Google Cloud resources from a command-line interface.

The main executable is:

```bash
gcloud
```

It supports operations such as:

* Creating and managing projects.
* Managing Compute Engine instances.
* Configuring VPC networks.
* Managing IAM permissions.
* Enabling and disabling APIs.
* Deploying Cloud Run services.
* Managing Kubernetes Engine clusters.
* Inspecting cloud resources.
* Automating infrastructure operations.

Example:

```bash
gcloud compute instances list
```

This command lists Compute Engine virtual machine instances accessible within the active project.

Google Cloud CLI commands communicate with Google Cloud services through their APIs.

# 🗁 Google Cloud CLI Architecture

The CLI acts as an interface between the administrator and Google Cloud services.

```mermaid
flowchart TD
    A["Administrator"]
    B["Terminal"]
    C["Google Cloud CLI"]
    D["Authentication"]
    E["Google Cloud APIs"]

    A --> B
    B --> C
    C --> D
    D --> E

    E --> F["Compute Engine"]
    E --> G["Cloud Storage"]
    E --> H["Cloud SQL"]
    E --> I["VPC Networks"]
    E --> J["Cloud Run"]
```

The CLI handles command parsing, configuration, authentication, and communication with Google Cloud APIs.

# 🗁 Google Cloud CLI Components

Google Cloud CLI includes several command-line tools and components.

| Component | Purpose |
|---|---|
| `gcloud` | Manages Google Cloud resources and services |
| `gcloud auth` | Manages CLI authentication |
| `gcloud config` | Manages CLI configurations |
| `gcloud compute` | Manages Compute Engine resources |
| `gcloud projects` | Manages Google Cloud projects |
| `gcloud services` | Manages enabled APIs and services |
| `gcloud storage` | Manages Cloud Storage resources |
| `gsutil` | Legacy and specialized Cloud Storage command-line utility |
| `bq` | BigQuery command-line tool |
| `kubectl` | Manages Kubernetes resources and clusters |

Some tools are installed separately or through optional CLI components, depending on the installation method.

For new Cloud Storage workflows, prefer `gcloud storage` where it supports the required operation.

# 🗁 Installing Google Cloud CLI

Google Cloud CLI supports major operating systems, including:

* Linux.
* Windows.
* macOS.

The installation process depends on the operating system.

# 🗁 Installing on Linux

Google provides installation packages and instructions for supported Linux distributions.

For Debian and Ubuntu-based systems, follow the official installation instructions to configure Google's package repository.

A typical installation workflow is:

```bash
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates gnupg curl
```

Configure the Google Cloud CLI package repository using the current instructions for your distribution, then install:

```bash
sudo apt-get update
sudo apt-get install google-cloud-cli
```

Verify the installation:

```bash
gcloud version
```

The package name and repository setup can vary by Linux distribution and release.

Official installation instructions:

[Install Google Cloud CLI on Linux](https://cloud.google.com/sdk/docs/install)

# 🗁 Installing on Windows

On Windows, Google provides an installer for Google Cloud CLI.

Steps:

1. Open the official Google Cloud CLI installation page.
2. Download the Windows installer.
3. Run the installer.
4. Follow the installation wizard.
5. Select the required installation options.
6. Complete the installation.
7. Open PowerShell or Command Prompt.
8. Verify the installation.

Check the version:

```powershell
gcloud version
```

Initialize the CLI:

```powershell
gcloud init
```

Official installation instructions:

[Install Google Cloud CLI on Windows](https://cloud.google.com/sdk/docs/install)

# 🗁 Installing on macOS

Google Cloud CLI can be installed on macOS using the official installer or supported package-management methods.

Using Homebrew:

```bash
brew install --cask google-cloud-sdk
```

After installation, verify:

```bash
gcloud version
```

Initialize the CLI:

```bash
gcloud init
```

Official installation instructions:

[Install Google Cloud CLI on macOS](https://cloud.google.com/sdk/docs/install)

# 🗁 Verifying the Installation

After installation, verify that the executable is available.

Display the version:

```bash
gcloud version
```

Display the installation information:

```bash
gcloud info
```

Display the executable location on Linux or macOS:

```bash
which gcloud
```

On Windows PowerShell:

```powershell
Get-Command gcloud
```

Display available command groups:

```bash
gcloud help
```

If the terminal cannot locate `gcloud`, check the installation directory and ensure that it is included in the system's PATH environment variable.

# 🗁 Initializing Google Cloud CLI

The `gcloud init` command provides an interactive initialization process.

It helps configure:

* Google account authentication.
* Default Google Cloud project.
* Default Compute Engine region.
* Default Compute Engine zone.

Initialize the CLI:

```bash
gcloud init
```

A typical initialization workflow is:

```mermaid
flowchart TD
    A["Run gcloud init"]
    B["Authenticate Google Account"]
    C["Select Configuration"]
    D["Select Google Cloud Project"]
    E["Configure Default Region"]
    F["Configure Default Zone"]
    G["CLI Ready"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

Initialization is interactive, so the exact prompts depend on the environment and existing configuration.

# 🗁 Authentication with Google Cloud

Authentication establishes the identity used by Google Cloud CLI when making authenticated requests.

The common user authentication command is:

```bash
gcloud auth login
```

This opens a browser-based authentication flow.

After authentication, the CLI can use the selected Google account for supported operations.

List authenticated accounts:

```bash
gcloud auth list
```

Display the active account:

```bash
gcloud config get-value account
```

Switch the active account:

```bash
gcloud config set account developer@example.com
```

Revoke an account's CLI credentials:

```bash
gcloud auth revoke developer@example.com
```

Authentication and authorization are different:

* Authentication establishes who you are.
* Authorization determines what you are allowed to do.

A successfully authenticated account can still receive permission errors if it lacks the required IAM permissions.

# 🗁 Application Default Credentials

**Application Default Credentials (ADC)** is a credential discovery mechanism used by Google Cloud client libraries and application development tools.

ADC allows applications to obtain credentials without hardcoding authentication logic for each environment.

For local development:

```bash
gcloud auth application-default login
```

This creates local ADC credentials for supported client libraries.

A crucial distinction:

| Command | Purpose |
|---|---|
| `gcloud auth login` | Authenticates the Google Cloud CLI |
| `gcloud auth application-default login` | Configures local Application Default Credentials |

These credentials are separate and should not be assumed to be interchangeable.

For example, a developer may successfully execute:

```bash
gcloud projects list
```

while an application using a Google Cloud client library still needs ADC configured.

In production environments, prefer appropriate workload identity mechanisms or service account impersonation rather than distributing long-lived service account keys.

# 🗁 Understanding Google Cloud CLI Configuration

A CLI configuration stores settings used by Google Cloud CLI commands.

Common configuration properties include:

* Active account.
* Default project.
* Default region.
* Default zone.
* Other command-specific properties.

Display the current configuration:

```bash
gcloud config list
```

Display the active project:

```bash
gcloud config get-value project
```

Display the active account:

```bash
gcloud config get-value account
```

Display the default region:

```bash
gcloud config get-value compute/region
```

Display the default zone:

```bash
gcloud config get-value compute/zone
```

# 🗁 Setting the Default Project

Set the default project:

```bash
gcloud config set project ecommerce-development
```

Verify the active project:

```bash
gcloud config get-value project
```

You can also override the configured project for a single command:

```bash
gcloud compute instances list \
  --project=ecommerce-production
```

Explicit project selection is useful when managing multiple environments.

# 🗁 Setting the Default Region and Zone

Set the default Compute Engine region:

```bash
gcloud config set compute/region asia-south1
```

Set the default Compute Engine zone:

```bash
gcloud config set compute/zone asia-south1-a
```

Verify the configuration:

```bash
gcloud config list
```

Remove a default region:

```bash
gcloud config unset compute/region
```

Remove a default zone:

```bash
gcloud config unset compute/zone
```

These settings provide defaults for commands that support them. They do not change the actual location of existing resources.

# 🗁 Named CLI Configurations

Google Cloud CLI supports multiple named configurations.

A configuration allows you to maintain a separate set of settings for different accounts, projects, or environments.

For example:

```text
default
development
staging
production
```

Create a configuration:

```bash
gcloud config configurations create development
```

Activate a configuration:

```bash
gcloud config configurations activate development
```

List configurations:

```bash
gcloud config configurations list
```

Describe a configuration:

```bash
gcloud config configurations describe development
```

Set configuration properties:

```bash
gcloud config set project ecommerce-development
gcloud config set compute/region asia-south1
gcloud config set compute/zone asia-south1-a
```

Create a production configuration:

```bash
gcloud config configurations create production
```

Activate it:

```bash
gcloud config configurations activate production
```

Configure production settings:

```bash
gcloud config set project ecommerce-production
gcloud config set compute/region asia-south1
gcloud config set compute/zone asia-south1-a
```

# 🗁 Multiple Environment Configuration Architecture

```mermaid
flowchart TD
    A["Google Cloud CLI"]
    A --> B["Development Configuration"]
    A --> C["Staging Configuration"]
    A --> D["Production Configuration"]

    B --> E["Development Project"]
    C --> F["Staging Project"]
    D --> G["Production Project"]

    E --> H["Development Resources"]
    F --> I["Staging Resources"]
    G --> J["Production Resources"]
```

Named configurations help reduce accidental operations against the wrong project.

However, activating a configuration does not isolate credentials or provide additional permissions. IAM still determines what the authenticated identity can access.

# 🗁 Understanding Command Structure

Google Cloud CLI commands follow a hierarchical structure.

A typical command contains:

```text
gcloud GROUP SUBGROUP COMMAND FLAGS
```

Example:

```bash
gcloud compute instances create web-server \
  --zone=asia-south1-a \
  --machine-type=e2-medium
```

Command breakdown:

| Element | Description |
|---|---|
| `gcloud` | Main CLI executable |
| `compute` | Service command group |
| `instances` | Resource subgroup |
| `create` | Operation |
| `web-server` | Resource name |
| `--zone` | Location flag |
| `--machine-type` | Machine configuration flag |

The exact command structure depends on the service and resource.

# 🗁 Getting Help

Google Cloud CLI provides built-in documentation.

Display general help:

```bash
gcloud help
```

Display command-specific help:

```bash
gcloud compute --help
```

Display instance command help:

```bash
gcloud compute instances --help
```

Display create command help:

```bash
gcloud compute instances create --help
```

Display version information:

```bash
gcloud version
```

Help output is especially useful when discovering supported flags and command options.

# 🗁 Managing Google Cloud Projects

List accessible projects:

```bash
gcloud projects list
```

Describe a project:

```bash
gcloud projects describe ecommerce-development
```

Create a project:

```bash
gcloud projects create ecommerce-development \
  --name="E-Commerce Development"
```

Set the active project:

```bash
gcloud config set project ecommerce-development
```

Project creation may require permissions at the organization or folder level.

# 🗁 Managing Google Cloud APIs

List enabled APIs:

```bash
gcloud services list --enabled
```

List available APIs:

```bash
gcloud services list --available
```

Enable an API:

```bash
gcloud services enable compute.googleapis.com
```

Enable multiple APIs:

```bash
gcloud services enable \
  compute.googleapis.com \
  storage.googleapis.com \
  sqladmin.googleapis.com
```

Disable an API:

```bash
gcloud services disable compute.googleapis.com
```

Disabling an API can affect workloads that depend on it. Review service dependencies before disabling APIs in an active environment.

# 🗁 Managing Compute Engine Instances

List virtual machines:

```bash
gcloud compute instances list
```

Describe an instance:

```bash
gcloud compute instances describe web-server \
  --zone=asia-south1-a
```

Create an instance:

```bash
gcloud compute instances create web-server \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud
```

Start an instance:

```bash
gcloud compute instances start web-server \
  --zone=asia-south1-a
```

Stop an instance:

```bash
gcloud compute instances stop web-server \
  --zone=asia-south1-a
```

Delete an instance:

```bash
gcloud compute instances delete web-server \
  --zone=asia-south1-a
```

These operations require appropriate permissions and available project quotas.

# 🗁 Managing Cloud Storage

List buckets:

```bash
gcloud storage buckets list
```

Create a bucket:

```bash
gcloud storage buckets create gs://hands-on-notes-demo \
  --location=ASIA-SOUTH1
```

List objects:

```bash
gcloud storage ls gs://hands-on-notes-demo
```

Upload a file:

```bash
gcloud storage cp report.pdf \
  gs://hands-on-notes-demo/
```

Download a file:

```bash
gcloud storage cp \
  gs://hands-on-notes-demo/report.pdf \
  ./report.pdf
```

Delete an object:

```bash
gcloud storage rm \
  gs://hands-on-notes-demo/report.pdf
```

The example bucket name must be globally unique.

# 🗁 Output Formats

Google Cloud CLI supports multiple output formats.

Common formats include:

* `json`
* `yaml`
* `table`
* `csv`
* `value`
* `text`

Example using JSON:

```bash
gcloud projects list --format=json
```

Example using YAML:

```bash
gcloud projects describe ecommerce-development \
  --format=yaml
```

Example using a table:

```bash
gcloud compute instances list \
  --format="table(name,zone,status)"
```

Example extracting a single value:

```bash
gcloud projects describe ecommerce-development \
  --format="value(projectId)"
```

Structured output is particularly useful in automation scripts.

# 🗁 Filtering Command Results

Filters allow you to select resources matching specific conditions.

List running instances:

```bash
gcloud compute instances list \
  --filter="status=RUNNING"
```

Filter by zone:

```bash
gcloud compute instances list \
  --filter="zone:asia-south1-a"
```

Filter by instance name:

```bash
gcloud compute instances list \
  --filter="name:web-server"
```

Combine conditions:

```bash
gcloud compute instances list \
  --filter="status=RUNNING AND zone:asia-south1-a"
```

Filters help reduce unnecessary output when managing large environments.

# 🗁 Sorting and Limiting Results

Use the `--sort-by` flag to sort results.

Example:

```bash
gcloud compute instances list \
  --sort-by=name
```

Sort in descending order:

```bash
gcloud compute instances list \
  --sort-by="~name"
```

Limit results:

```bash
gcloud compute instances list \
  --limit=10
```

Combining filters, sorting, and output formatting makes CLI results easier to process.

# 🗁 Global Flags

Global flags modify the behavior of many Google Cloud CLI commands.

Common flags include:

| Flag | Purpose |
|---|---|
| `--project` | Selects the target project |
| `--account` | Specifies the account to use |
| `--configuration` | Selects a named configuration |
| `--format` | Controls output formatting |
| `--filter` | Filters returned results |
| `--limit` | Limits the number of results |
| `--quiet` | Disables interactive confirmation prompts where supported |
| `--verbosity` | Controls command logging verbosity |

Example:

```bash
gcloud compute instances list \
  --project=ecommerce-production \
  --format="table(name,zone,status)"
```

For destructive commands, avoid blindly using `--quiet` in automation. Ensure that the target project and resource selection are explicitly validated.

# 🗁 Environment Variables

Google Cloud CLI supports environment variables for configuration and execution.

Examples include:

```bash
CLOUDSDK_CORE_PROJECT=ecommerce-development
```

Set an environment variable in Linux or macOS:

```bash
export CLOUDSDK_CORE_PROJECT=ecommerce-development
```

Set it in PowerShell:

```powershell
$env:CLOUDSDK_CORE_PROJECT = "ecommerce-development"
```

Environment variables can provide configuration overrides for supported CLI properties.

For repeatable automation, explicitly document required environment variables and avoid relying on hidden shell state.

# 🗁 Updating Google Cloud CLI

Keeping the CLI updated provides access to newer commands, bug fixes, and service capabilities.

Check the installed version:

```bash
gcloud version
```

Update components where supported by the installation method:

```bash
gcloud components update
```

List installed components:

```bash
gcloud components list
```

Some package-managed installations require updates through the operating system's package manager rather than the CLI component manager.

Follow the update instructions for the installation method you originally used.

# 🗁 Installing Additional Components

Google Cloud CLI supports optional components.

List available components:

```bash
gcloud components list
```

Install a supported component:

```bash
gcloud components install COMPONENT_ID
```

Remove a component:

```bash
gcloud components remove COMPONENT_ID
```

The component ID must match an available component.

Optional components can provide additional utilities and integrations that are not included in every installation.

# 🗁 Service Account Impersonation

Service account impersonation allows an authorized identity to obtain short-lived credentials for a service account.

This is useful for administrative automation and workload access without distributing long-lived service account keys.

Example:

```bash
gcloud compute instances list \
  --impersonate-service-account=deployment@example-project.iam.gserviceaccount.com
```

The initiating identity needs permission to impersonate the target service account, commonly through the Service Account Token Creator role or an appropriately scoped custom role.

Impersonation does not automatically grant permissions to the service account. The service account must also have the required permissions on the target resources.

# 🗁 CLI Automation with Shell Scripts

Google Cloud CLI can be integrated into Bash scripts to automate repetitive administrative tasks.

Example: List Compute Engine instances.

```bash
#!/usr/bin/env bash

set -euo pipefail

PROJECT_ID="ecommerce-development"

echo "Using project: ${PROJECT_ID}"

gcloud compute instances list \
  --project="${PROJECT_ID}" \
  --format="table(name,zone,status)"

echo "Instance listing completed."
```

Run the script:

```bash
chmod +x list-instances.sh
./list-instances.sh
```

The `set -euo pipefail` statement helps scripts fail when commands return errors, unset variables are referenced, or pipelines fail.

# 🗁 Automating Multiple Cloud Operations

A deployment script can execute multiple Google Cloud operations in sequence.

Example:

```bash
#!/usr/bin/env bash

set -euo pipefail

PROJECT_ID="ecommerce-development"
REGION="asia-south1"
ZONE="asia-south1-a"

gcloud config set project "${PROJECT_ID}"

gcloud config set compute/region "${REGION}"

gcloud config set compute/zone "${ZONE}"

gcloud services enable \
  compute.googleapis.com \
  --project="${PROJECT_ID}"

gcloud compute instances list \
  --project="${PROJECT_ID}"

echo "Google Cloud configuration completed."
```

For production automation, consider using explicit flags instead of modifying shared CLI configuration.

# 🗁 CI/CD Integration

Google Cloud CLI can be used in CI/CD pipelines to automate deployment workflows.

A typical pipeline might:

1. Authenticate to Google Cloud.
2. Select the target project.
3. Build an application artifact.
4. Push the artifact to a registry.
5. Deploy the application.
6. Verify the deployment.

```mermaid
flowchart TD
    A["Code Repository"]
    B["CI/CD Pipeline"]
    C["Google Cloud Authentication"]
    D["Build Application"]
    E["Push Container Image"]
    F["Deploy with gcloud"]
    G["Verify Deployment"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

For production CI/CD, use Workload Identity Federation or another supported short-lived credential mechanism instead of storing long-lived service account keys whenever possible.

# 🗁 Google Cloud CLI vs Client Libraries

Google Cloud CLI and client libraries both provide programmatic access to Google Cloud, but they serve different purposes.

| Feature | Google Cloud CLI | Client Libraries |
|---|---|---|
| Primary use | Infrastructure administration | Application development |
| Interface | Terminal commands | Programming languages |
| Automation | Shell scripts and pipelines | Application code and services |
| Authentication | CLI credential configuration | ADC and supported credential providers |
| Example | `gcloud storage buckets list` | Storage client library |
| Best suited for | DevOps and cloud administration | Application integration |

For example, a developer might use `gcloud` to create a Cloud Storage bucket and a Python client library to upload files from an application.

# 🗁 Security Best Practices

**Use appropriate authentication**

Use user authentication for local administration and suitable workload identity mechanisms for automated environments.

**Avoid long-lived credentials**

Do not distribute service account key files unnecessarily.

**Use service account impersonation**

Prefer short-lived impersonated credentials where supported.

**Apply least privilege**

Grant only the permissions required by the CLI user or service account.

**Use separate configurations**

Maintain separate configurations for development, staging, and production.

**Specify projects explicitly**

Use `--project` in critical scripts to avoid operating on an unintended project.

**Protect shell history**

Avoid placing passwords, tokens, or private keys directly in command arguments.

**Review destructive operations**

Validate resource identifiers and target environments before deletion or modification.

**Keep the CLI updated**

Use supported installation and update procedures.

**Audit automation**

Review scripts and CI/CD workflows that execute administrative commands.

# 🗁 Practical Lab: Configure Google Cloud CLI

In this lab, you will install, authenticate, configure, and use Google Cloud CLI.

**Requirements**

* Linux, Windows, or macOS.
* Google Cloud account.
* Google Cloud project.
* Appropriate project permissions.
* Google Cloud CLI installed.

**Step 1: Verify installation**

```bash
gcloud version
```

**Step 2: Authenticate**

```bash
gcloud auth login
```

**Step 3: Inspect authenticated accounts**

```bash
gcloud auth list
```

**Step 4: Initialize the CLI**

```bash
gcloud init
```

**Step 5: Select a project**

```bash
gcloud config set project hands-on-notes-dev
```

**Step 6: Configure a region**

```bash
gcloud config set compute/region asia-south1
```

**Step 7: Configure a zone**

```bash
gcloud config set compute/zone asia-south1-a
```

**Step 8: Inspect the configuration**

```bash
gcloud config list
```

**Step 9: List available regions**

```bash
gcloud compute regions list
```

**Step 10: List enabled APIs**

```bash
gcloud services list --enabled
```

**Step 11: Create a development configuration**

```bash
gcloud config configurations create development
```

Configure its project:

```bash
gcloud config set project hands-on-notes-dev
```

**Step 12: List configurations**

```bash
gcloud config configurations list
```

**Expected Result**

You should be able to:

* Verify the CLI installation.
* Authenticate with Google Cloud.
* Select a project.
* Configure default deployment locations.
* Inspect enabled APIs.
* Create and manage named configurations.
* Execute basic resource-management commands.

# 🗁 Troubleshooting Common CLI Issues

| Problem | Possible Cause | Solution |
|---|---|---|
| `gcloud: command not found` | CLI missing or PATH not configured | Verify installation and PATH |
| Authentication failure | Expired or invalid credentials | Run `gcloud auth login` |
| Permission denied | Missing IAM permissions | Request the required role |
| Project not found | Incorrect project ID or insufficient visibility | Verify the project and account |
| API not enabled | Required service API is disabled | Enable the relevant API |
| Invalid region or zone | Incorrect location identifier | Check available regions and zones |
| Quota exceeded | Resource quota reached | Review quota usage and request an increase |
| Configuration confusion | Wrong named configuration active | Run `gcloud config configurations list` |
| ADC authentication failure | Application credentials not configured | Run `gcloud auth application-default login` for local development |
| Component installation failure | Unsupported installation method or unavailable component | Follow the installation method's update instructions |
| Service account impersonation denied | Missing impersonation permission | Review service account IAM permissions |

# 🗁 Knowledge Check

1. What is Google Cloud CLI?
2. What is the primary executable used to manage Google Cloud resources?
3. What does `gcloud init` configure?
4. What is the difference between `gcloud auth login` and `gcloud auth application-default login`?
5. How can you configure a default Google Cloud project?
6. What is the purpose of named CLI configurations?
7. How can you list Compute Engine instances?
8. What is the purpose of the `--format` flag?
9. How can you filter resources by status?
10. What is service account impersonation?
11. Why should production automation avoid unnecessary long-lived credentials?
12. How can Google Cloud CLI be integrated into CI/CD pipelines?

# 🗁 Official Documentation

* [Google Cloud CLI Documentation](https://cloud.google.com/sdk/docs)
* [Google Cloud CLI Installation](https://cloud.google.com/sdk/docs/install)
* [Google Cloud CLI Command Reference](https://cloud.google.com/sdk/gcloud/reference)
* [Google Cloud CLI Initialization](https://cloud.google.com/sdk/docs/initializing)
* [Google Cloud CLI Authentication](https://cloud.google.com/sdk/docs/authorizing)
* [Google Cloud CLI Configurations](https://cloud.google.com/sdk/docs/configurations)
* [Application Default Credentials](https://cloud.google.com/docs/authentication/application-default-credentials)
* [Service Account Impersonation](https://cloud.google.com/iam/docs/service-account-impersonation)
* [Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation)
