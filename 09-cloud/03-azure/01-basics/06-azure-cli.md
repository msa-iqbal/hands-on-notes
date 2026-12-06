# Azure CLI

**Azure Command-Line Interface (Azure CLI)** is a cross-platform command-line tool used to create, configure, manage, and automate Azure resources.

It allows developers, administrators, and DevOps engineers to interact with Azure services through terminal commands instead of relying entirely on the graphical Azure Portal.

Azure CLI supports Windows, Linux, and macOS. It can also be used through Azure Cloud Shell, which provides a browser-based command-line environment.

Azure CLI is particularly useful for:

* Infrastructure automation.
* Resource provisioning.
* Cloud administration.
* CI/CD pipelines.
* Deployment scripting.
* Resource monitoring.
* Infrastructure-as-code workflows.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Azure CLI and its architecture.
* Install Azure CLI on different operating systems.
* Authenticate with Azure.
* Manage subscriptions and resource groups.
* Create and manage Azure resources.
* Use Azure CLI commands and output formats.
* Filter and query command results using JMESPath.
* Write reusable Azure CLI scripts.
* Troubleshoot common Azure CLI problems.

# 🗁 What Is Azure CLI?

Azure CLI is a command-line management tool that communicates with Azure management services.

It provides commands for managing resources such as:

* Virtual Machines.
* Resource Groups.
* Storage Accounts.
* Virtual Networks.
* Databases.
* App Services.
* Kubernetes clusters.
* Identity and access management.

Example:

```bash
az group list --output table
```

This command retrieves resource groups accessible within the currently selected subscription.

Official documentation:

[Azure CLI Documentation](https://learn.microsoft.com/en-us/cli/azure/)

# 🗁 Azure CLI Architecture

Azure CLI acts as a client that sends management requests to Azure services.

```mermaid
flowchart TD
    A["Administrator or Developer"] --> B["Terminal"]
    B --> C["Azure CLI"]
    C --> D["Authentication"]
    D --> E["Azure Resource Manager"]
    E --> F["Azure Resource Providers"]
    F --> G["Virtual Machines"]
    F --> H["Storage Accounts"]
    F --> I["Virtual Networks"]
    F --> J["Databases"]
```

The general process is:

1. A user executes an Azure CLI command.
2. Azure CLI processes the command and its arguments.
3. Authentication credentials are used to authorize the request.
4. The request is sent to the appropriate Azure management endpoint.
5. Azure processes the operation.
6. Azure CLI displays the result.

# 🗁 Azure CLI vs Azure PowerShell

Azure CLI and Azure PowerShell are both command-line management tools, but they use different command structures and scripting environments.

| Feature | Azure CLI | Azure PowerShell |
|---|---|---|
| Command prefix | `az` | `Get-Az`, `New-Az`, `Set-Az` |
| Interface | Command-line | PowerShell |
| Output | JSON, table, TSV and other formats | PowerShell objects |
| Scripting | Bash, PowerShell, Python and other shell environments | PowerShell |
| Operating systems | Windows, Linux, macOS | Windows, Linux, macOS |
| Automation | Excellent | Excellent |
| Best suited for | Cross-platform CLI workflows | PowerShell administration |

Azure CLI is often convenient for shell scripting and cross-platform automation.

Azure PowerShell is especially useful when working with PowerShell objects and existing PowerShell automation.

# 🗁 Installing Azure CLI on Windows

Azure CLI can be installed on Windows using the official MSI installer or Windows package management tools.

**Option 1: MSI Installer**

1. Open the official installation documentation.
2. Download the Windows MSI installer.
3. Run the installer.
4. Follow the installation wizard.
5. Open PowerShell or Command Prompt.
6. Verify the installation.

Official installation guide:

[Install Azure CLI on Windows](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows)

**Option 2: Using Winget**

```powershell
winget install --exact --id Microsoft.AzureCLI
```

**Verify installation:**

```powershell
az version
```

# 🗁 Installing Azure CLI on Ubuntu Linux

Azure CLI can be installed on Ubuntu using Microsoft's package repository.

Update the package index:

```bash
sudo apt-get update
```

Install the required packages:

```bash
sudo apt-get install -y ca-certificates curl apt-transport-https lsb-release gnupg
```

Install Azure CLI using Microsoft's official installation instructions:

[Install Azure CLI on Linux](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-linux)

On supported Ubuntu releases, the repository-based installation generally uses Microsoft's signing key and package repository before installing the `azure-cli` package.

After installation, verify:

```bash
az version
```

# 🗁 Installing Azure CLI on macOS

Azure CLI can be installed on macOS using Homebrew.

```bash
brew update
```

Install Azure CLI:

```bash
brew install azure-cli
```

Verify:

```bash
az version
```

Official installation guide:

[Install Azure CLI on macOS](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-macos)

# 🗁 Updating Azure CLI

Keeping Azure CLI updated provides access to new commands, improvements, and bug fixes.

On Windows with Winget:

```powershell
winget upgrade --exact --id Microsoft.AzureCLI
```

On Ubuntu:

```bash
sudo apt-get update
sudo apt-get install --only-upgrade -y azure-cli
```

On macOS:

```bash
brew update
brew upgrade azure-cli
```

Check the installed version:

```bash
az version
```

# 🗁 Azure CLI Command Structure

Azure CLI commands follow a hierarchical structure.

General syntax:

```bash
az <group> <subgroup> <command> [arguments] [options]
```

Example:

```bash
az group create \
  --name rg-webapp-dev \
  --location eastus
```

Command components:

| Component | Meaning |
|---|---|
| `az` | Azure CLI executable |
| `group` | Resource group command group |
| `create` | Operation |
| `--name` | Resource group name parameter |
| `--location` | Azure region parameter |

Other examples:

```bash
az vm list
```

```bash
az storage account list
```

```bash
az network vnet list
```

The command group identifies the Azure service or resource category, while the command specifies the operation.

# 🗁 Azure CLI Help System

Azure CLI includes built-in documentation.

Display general help:

```bash
az --help
```

Display help for a command group:

```bash
az group --help
```

Display help for a specific command:

```bash
az group create --help
```

Display help for virtual machine commands:

```bash
az vm --help
```

The help system is useful for discovering available parameters and command options.

# 🗁 Azure CLI Authentication

Azure CLI authentication allows users and applications to access Azure resources.

The authentication method depends on the execution environment and identity type.

Common authentication methods include:

* Interactive browser authentication.
* Device code authentication.
* Service principal authentication.
* Managed identity authentication.
* Workload identity federation in supported automation environments.

# 🗁 Interactive Login

For local development and administration, interactive login is a common authentication method.

```bash
az login
```

Azure CLI opens a browser for authentication.

After successful authentication, the CLI displays the available subscriptions.

Inspect the authenticated account:

```bash
az account show --output json
```

Display the current account in table format:

```bash
az account show --output table
```

# 🗁 Device Code Authentication

Device code authentication is useful when the browser cannot be opened automatically from the command-line environment.

```bash
az login --use-device-code
```

Azure CLI displays a code and an authentication URL.

Follow the instructions to complete authentication in a browser.

This method is useful for remote terminals and certain server environments.

# 🗁 Service Principal Authentication

A service principal is an application identity used to authenticate automation and software workloads.

A service principal can be used in CI/CD pipelines and deployment scripts.

Example:

```bash
az login \
  --service-principal \
  --username "APPLICATION_CLIENT_ID" \
  --password "CLIENT_SECRET" \
  --tenant "TENANT_ID"
```

The service principal must have the necessary Azure permissions.

For production automation, prefer managed identities or workload identity federation when supported rather than relying on long-lived client secrets.

Never commit credentials or secrets to source control.

# 🗁 Managed Identity Authentication

Managed identities allow Azure resources to authenticate to supported Azure services without managing credentials manually.

For example, a virtual machine with an assigned managed identity can authenticate using:

```bash
az login --identity
```

For a user-assigned managed identity:

```bash
az login \
  --identity \
  --username "MANAGED_IDENTITY_CLIENT_ID"
```

The identity must have the appropriate role assignments for the requested operations.

# 🗁 Managing Azure Subscriptions

An Azure subscription provides a resource management and billing boundary.

List available subscriptions:

```bash
az account list --output table
```

Display the active subscription:

```bash
az account show --output table
```

Select a subscription:

```bash
az account set \
  --subscription "SUBSCRIPTION_ID"
```

Display subscription details:

```bash
az account show --output json
```

Filter enabled subscriptions:

```bash
az account list \
  --query "[?state=='Enabled'].{Name:name,Id:id}" \
  --output table
```

Selecting the correct subscription before deploying resources helps prevent accidental deployments into the wrong environment.

# 🗁 Managing Resource Groups

Azure CLI provides commands for managing resource groups.

Create a resource group:

```bash
az group create \
  --name rg-hands-on-dev \
  --location eastus
```

List resource groups:

```bash
az group list --output table
```

Display a resource group:

```bash
az group show \
  --name rg-hands-on-dev \
  --output json
```

Update resource group tags:

```bash
az group update \
  --name rg-hands-on-dev \
  --set tags.Environment=Development \
        tags.Owner=Engineering
```

List resources inside a resource group:

```bash
az resource list \
  --resource-group rg-hands-on-dev \
  --output table
```

Delete a resource group:

```bash
az group delete \
  --name rg-hands-on-dev \
  --yes
```

Deleting a resource group can delete the resources contained within it.

# 🗁 Azure CLI Output Formats

Azure CLI supports multiple output formats.

Common formats include:

| Format | Description |
|---|---|
| `json` | Structured JSON output |
| `jsonc` | JSON with color formatting |
| `table` | Human-readable table |
| `tsv` | Tab-separated values |
| `yaml` | YAML representation |

Example:

```bash
az group list --output json
```

```bash
az group list --output jsonc
```

```bash
az group list --output table
```

```bash
az group list --output tsv
```

For automation, JSON or TSV output is generally more suitable than formatted tables.

# 🗁 Filtering Results with JMESPath

Azure CLI supports JMESPath expressions through the `--query` option.

JMESPath is a query language used to extract information from JSON data.

List only resource group names:

```bash
az group list \
  --query "[].name" \
  --output table
```

Display resource group names and locations:

```bash
az group list \
  --query "[].{Name:name,Location:location}" \
  --output table
```

Filter resource groups located in East US:

```bash
az group list \
  --query "[?location=='eastus']" \
  --output table
```

Retrieve the first resource group:

```bash
az group list \
  --query "[0]" \
  --output json
```

Display enabled subscriptions:

```bash
az account list \
  --query "[?state=='Enabled'].name" \
  --output tsv
```

JMESPath makes Azure CLI useful for extracting structured information without requiring additional scripting tools.

# 🗁 Managing Virtual Machines

Azure CLI can manage the complete lifecycle of supported virtual machine resources.

List virtual machines:

```bash
az vm list --output table
```

List virtual machines with selected properties:

```bash
az vm list \
  --query "[].{Name:name,Location:location,ResourceGroup:resourceGroup}" \
  --output table
```

Show a virtual machine:

```bash
az vm show \
  --resource-group rg-webapp-dev \
  --name vm-webapp-dev
```

Start a virtual machine:

```bash
az vm start \
  --resource-group rg-webapp-dev \
  --name vm-webapp-dev
```

Stop a virtual machine:

```bash
az vm stop \
  --resource-group rg-webapp-dev \
  --name vm-webapp-dev
```

Deallocate a virtual machine:

```bash
az vm deallocate \
  --resource-group rg-webapp-dev \
  --name vm-webapp-dev
```

Restart a virtual machine:

```bash
az vm restart \
  --resource-group rg-webapp-dev \
  --name vm-webapp-dev
```

Stopping and deallocating are different operations. Deallocation releases compute allocation and generally stops compute billing for the VM, although associated resources such as disks and networking may continue to incur charges.

# 🗁 Managing Storage Accounts

Azure CLI supports storage account administration.

Create a storage account:

```bash
az storage account create \
  --name stwebappdev001 \
  --resource-group rg-webapp-dev \
  --location eastus \
  --sku Standard_LRS \
  --kind StorageV2
```

List storage accounts:

```bash
az storage account list \
  --output table
```

Show storage account information:

```bash
az storage account show \
  --name stwebappdev001 \
  --resource-group rg-webapp-dev
```

List supported storage account keys only when authorized:

```bash
az storage account keys list \
  --account-name stwebappdev001 \
  --resource-group rg-webapp-dev
```

Avoid exposing account keys in terminal logs or automation output. Prefer Microsoft Entra ID authentication for supported storage operations.

# 🗁 Managing Virtual Networks

Azure CLI can create and manage virtual networks.

Create a virtual network:

```bash
az network vnet create \
  --resource-group rg-webapp-dev \
  --name vnet-webapp-dev \
  --location eastus \
  --address-prefixes 10.10.0.0/16 \
  --subnet-name subnet-web \
  --subnet-prefixes 10.10.1.0/24
```

List virtual networks:

```bash
az network vnet list --output table
```

Show a virtual network:

```bash
az network vnet show \
  --resource-group rg-webapp-dev \
  --name vnet-webapp-dev
```

List subnets:

```bash
az network vnet subnet list \
  --resource-group rg-webapp-dev \
  --vnet-name vnet-webapp-dev \
  --output table
```

# 🗁 Azure CLI Configuration

Azure CLI supports configuration settings that control its behavior.

Display configuration:

```bash
az config get
```

Set a default output format:

```bash
az config set core.output=table
```

Set a default location:

```bash
az config set defaults.location=eastus
```

Set a default resource group:

```bash
az config set defaults.group=rg-webapp-dev
```

After configuring defaults, commands can omit certain parameters when appropriate.

For example:

```bash
az group show --name rg-webapp-dev
```

Defaults reduce repetitive command arguments but should be used carefully when working across multiple subscriptions and environments.

# 🗁 Azure CLI Extensions

Azure CLI extensions add commands and capabilities beyond the core CLI installation.

List installed extensions:

```bash
az extension list --output table
```

List available extensions:

```bash
az extension list-available --output table
```

Install an extension:

```bash
az extension add --name EXTENSION_NAME
```

Update an extension:

```bash
az extension update --name EXTENSION_NAME
```

Remove an extension:

```bash
az extension remove --name EXTENSION_NAME
```

Install extensions only from trusted sources and review their maintenance and compatibility requirements.

# 🗁 Azure CLI Scripting

Azure CLI commands can be combined into scripts to automate repetitive infrastructure tasks.

Example Bash script:

```bash
#!/usr/bin/env bash

set -euo pipefail

RESOURCE_GROUP="rg-webapp-dev"
LOCATION="eastus"

echo "Checking Azure authentication..."

az account show >/dev/null

echo "Creating resource group..."

az group create \
  --name "$RESOURCE_GROUP" \
  --location "$LOCATION" \
  --tags Environment=Development Owner=Engineering

echo "Resource group created successfully."

az group show \
  --name "$RESOURCE_GROUP" \
  --output table
```

Save the file as:

```text
create-resource-group.sh
```

Make it executable:

```bash
chmod +x create-resource-group.sh
```

Execute:

```bash
./create-resource-group.sh
```

The script uses `set -euo pipefail` to improve failure handling and prevent some common shell scripting errors.

# 🗁 Azure CLI Automation Workflow

Azure CLI can be integrated into automated infrastructure workflows.

```mermaid
flowchart TD
    A["Developer Pushes Code"] --> B["CI/CD Pipeline"]
    B --> C["Authenticate with Azure"]
    C --> D["Validate Configuration"]
    D --> E["Execute Azure CLI Commands"]
    E --> F["Deploy Azure Resources"]
    F --> G["Verify Deployment"]
    G --> H["Publish Deployment Result"]
```

Common automation platforms include:

* GitHub Actions.
* Azure DevOps Pipelines.
* Jenkins.
* GitLab CI/CD.
* Self-hosted automation runners.

Use workload identity federation or managed identities where supported to avoid storing long-lived credentials.

# 🗁 Azure CLI Error Handling

Command-line automation should handle errors explicitly.

A simple Bash example:

```bash
#!/usr/bin/env bash

set -euo pipefail

RESOURCE_GROUP="rg-webapp-dev"

if az group show --name "$RESOURCE_GROUP" >/dev/null 2>&1; then
    echo "Resource group already exists."
else
    echo "Creating resource group..."

    az group create \
      --name "$RESOURCE_GROUP" \
      --location eastus

    echo "Resource group created."
fi
```

This script checks whether a resource group exists before attempting creation.

For complex automation, also consider:

* Capturing standard error.
* Logging command output.
* Handling authentication expiration.
* Retrying transient failures appropriately.
* Validating command results.
* Avoiding accidental destructive operations.

# 🗁 Azure CLI Debugging

Azure CLI provides options for troubleshooting commands.

Display command help:

```bash
az vm create --help
```

Enable debug output:

```bash
az group list --debug
```

Display the CLI version:

```bash
az version
```

Inspect the active account:

```bash
az account show
```

Clear the local authentication session:

```bash
az logout
```

Authenticate again:

```bash
az login
```

Debug output may contain sensitive operational details. Review it before sharing logs publicly.

# 🗁 Common Azure CLI Problems

**Command not found**

Possible causes:

* Azure CLI is not installed.
* The executable directory is not in the system PATH.
* The terminal was opened before installation completed.

Solutions:

```bash
az version
```

If the command is unavailable, verify the installation and reopen the terminal.

**Authentication failure**

Possible causes:

* Expired credentials.
* Incorrect tenant.
* Conditional Access requirements.
* Network connectivity issues.

Solutions:

```bash
az logout
az login
az account show
```

**Resource deployment fails**

Possible causes:

* Insufficient RBAC permissions.
* Incorrect resource configuration.
* Unsupported region.
* Quota limitations.
* Azure Policy restrictions.
* Resource provider registration issues.

Inspect the error output and deployment operations before retrying.

**Wrong subscription selected**

Inspect the active subscription:

```bash
az account show --output table
```

Select the intended subscription:

```bash
az account set \
  --subscription "SUBSCRIPTION_ID"
```

**Resource provider not registered**

Inspect provider status:

```bash
az provider show \
  --namespace Microsoft.Compute \
  --query registrationState \
  --output tsv
```

Register it when required:

```bash
az provider register \
  --namespace Microsoft.Compute
```

# 🗁 Best Practices

* Keep Azure CLI updated.
* Use the official installation instructions.
* Authenticate using the appropriate identity method.
* Prefer managed identities or workload identity federation for supported automation.
* Never commit credentials or secrets to source control.
* Verify the active subscription before deployments.
* Use meaningful resource names and consistent tags.
* Use JSON or TSV output for automation.
* Use JMESPath to filter command results.
* Write scripts with explicit error handling.
* Use infrastructure-as-code tools for repeatable deployments.
* Review destructive operations before execution.
* Avoid exposing sensitive output in logs.
* Use RBAC and least-privilege permissions.
* Test automation in development environments before production.

# 🗁 Practical Lab: Manage Azure Resources Using Azure CLI

In this lab, you will authenticate with Azure, create a resource group, inspect it, and practice resource management commands.

**Step 1: Verify Azure CLI installation**

```bash
az version
```

**Step 2: Authenticate**

```bash
az login
```

**Step 3: Inspect subscriptions**

```bash
az account list --output table
```

**Step 4: Select a subscription**

```bash
az account set \
  --subscription "SUBSCRIPTION_ID"
```

**Step 5: Verify the active subscription**

```bash
az account show --output table
```

**Step 6: Create a resource group**

```bash
az group create \
  --name rg-hands-on-cli \
  --location eastus
```

**Step 7: Add tags**

```bash
az group update \
  --name rg-hands-on-cli \
  --set tags.Environment=Development \
        tags.Project=HandsOnNotes
```

**Step 8: Inspect the resource group**

```bash
az group show \
  --name rg-hands-on-cli \
  --output json
```

**Step 9: List resource groups**

```bash
az group list \
  --output table
```

**Step 10: Filter resource groups using JMESPath**

```bash
az group list \
  --query "[].{Name:name,Location:location}" \
  --output table
```

**Step 11: Inspect resources**

```bash
az resource list \
  --resource-group rg-hands-on-cli \
  --output table
```

**Step 12: Delete the lab resource group**

After confirming that it contains no required resources:

```bash
az group delete \
  --name rg-hands-on-cli \
  --yes
```

**Step 13: Verify deletion**

```bash
az group exists \
  --name rg-hands-on-cli
```

Expected result:

```text
false
```

# 🗁 Knowledge Check

1. What is Azure CLI?
2. Which operating systems support Azure CLI?
3. What is the general structure of an Azure CLI command?
4. How do you install Azure CLI on Windows?
5. Which command verifies the installed Azure CLI version?
6. How do you authenticate interactively?
7. What is device code authentication?
8. What is a service principal?
9. What is a managed identity?
10. How do you list available Azure subscriptions?
11. How do you select an active subscription?
12. What is the purpose of the `--output` option?
13. What is JMESPath?
14. How do you create an Azure resource group?
15. What is the difference between stopping and deallocating a virtual machine?
16. What are Azure CLI extensions?
17. Why should automation scripts use explicit error handling?
18. Why are managed identities useful in cloud automation?

# 🗁 Summary

Azure CLI is a powerful command-line interface for managing Azure resources.

It supports authentication, subscription management, resource provisioning, configuration, monitoring, and automation.

Its cross-platform support, structured output, JMESPath filtering, and scripting capabilities make it useful for developers, system administrators, and DevOps engineers.

Combining Azure CLI with Bicep, ARM templates, and CI/CD pipelines enables repeatable and maintainable infrastructure management.

# 🗁 Official Documentation

* [Azure CLI Documentation](https://learn.microsoft.com/en-us/cli/azure/)
* [Install Azure CLI on Windows](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows)
* [Install Azure CLI on Linux](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-linux)
* [Install Azure CLI on macOS](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-macos)
* [Azure CLI Authentication](https://learn.microsoft.com/en-us/cli/azure/authenticate-azure-cli)
* [Azure CLI Configuration](https://learn.microsoft.com/en-us/cli/azure/azure-cli-configuration)
* [Azure CLI Query Documentation](https://learn.microsoft.com/en-us/cli/azure/query-azure-cli)
* [Azure CLI Reference](https://learn.microsoft.com/en-us/cli/azure/reference-index)
* [Azure Managed Identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)
