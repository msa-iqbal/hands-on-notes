# Deploy a Node.js Application to Azure

Azure provides several services for hosting Node.js applications. One of the simplest managed options is **Azure App Service**, which runs web applications without requiring you to manage the underlying virtual machines, operating system updates, or web server infrastructure.

This guide demonstrates how to deploy a Node.js application to Azure App Service using the Azure CLI and ZIP deployment.

By the end, you will know how to:

* Prepare a Node.js application for production.
* Create an Azure resource group and App Service.
* Configure the Node.js runtime and application settings.
* Deploy application files.
* Monitor logs and troubleshoot deployment issues.
* Configure application security and production settings.

# 🗁 Deployment Architecture

The application runs on Azure App Service. Azure manages the hosting infrastructure, while you manage the application code, configuration, and deployment process.

```mermaid
flowchart TD
    DEV["Developer"]
    CODE["Node.js Application"]
    CLI["Azure CLI"]
    RG["Azure Resource Group"]
    PLAN["App Service Plan"]
    APP["Azure App Service"]
    USERS["Users"]
    LOGS["Application Logs"]

    DEV --> CODE
    CODE --> CLI
    CLI --> RG
    RG --> PLAN
    PLAN --> APP
    USERS --> APP
    APP --> LOGS
```

# 🗁 Prerequisites

Install or prepare the following tools:

| Tool | Purpose |
|---|---|
| Node.js and npm | Develop and build the application |
| Azure account | Access Azure resources |
| Azure CLI | Create and manage Azure resources |
| Git | Manage application source code |

Install the Azure CLI by following the official documentation:

<https://learn.microsoft.com/cli/azure/install-azure-cli>

Verify the installations:

```bash
node --version
npm --version
az version
```

# 🗁 Prepare the Node.js Application

Create a project directory:

```bash
mkdir azure-node-app
cd azure-node-app
```

Initialize the project:

```bash
npm init -y
```

Create `server.js`:

```javascript
const http = require("node:http");

const PORT = Number(process.env.PORT) || 3000;

const server = http.createServer((req, res) => {
    if (req.url === "/health") {
        res.writeHead(200, {
            "Content-Type": "application/json"
        });

        return res.end(JSON.stringify({
            status: "healthy"
        }));
    }

    res.writeHead(200, {
        "Content-Type": "text/plain"
    });

    res.end("Node.js application running on Azure!");
});

server.listen(PORT, "0.0.0.0", () => {
    console.log(`Server listening on port ${PORT}`);
});
```

The application must listen on the port provided by the `PORT` environment variable. App Service supplies the appropriate port configuration.

Update `package.json`:

```json
{
  "name": "azure-node-app",
  "version": "1.0.0",
  "private": true,
  "description": "A Node.js application deployed to Azure App Service",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  }
}
```

Test the application locally:

```bash
npm start
```

Open:

```text
http://localhost:3000
```

Test the health endpoint:

```bash
curl http://localhost:3000/health
```

Expected response:

```json
{
  "status": "healthy"
}
```

Stop the local server after testing.

# 🗁 Sign in to Azure

Authenticate using the Azure CLI:

```bash
az login
```

If multiple subscriptions are available, list them:

```bash
az account list --output table
```

Select the subscription to use:

```bash
az account set --subscription "SUBSCRIPTION_ID"
```

Verify the active subscription:

```bash
az account show --output table
```

# 🗁 Define Deployment Variables

Set the deployment configuration.

```bash
RESOURCE_GROUP="rg-node-app"
LOCATION="eastus"
APP_NAME="node-app-unique-name"
PLAN_NAME="asp-node-app"
SKU="B1"
```

Replace `node-app-unique-name` with a globally unique name suitable for an Azure App Service hostname.

The resulting default application URL will be:

```text
https://node-app-unique-name.azurewebsites.net
```

The App Service name must be globally unique and comply with Azure naming requirements.

Choose a supported Azure region and an App Service plan SKU appropriate for your workload and budget.

# 🗁 Create a Resource Group

A resource group provides a logical container for related Azure resources.

```bash
az group create \
  --name "$RESOURCE_GROUP" \
  --location "$LOCATION"
```

Verify the resource group:

```bash
az group show \
  --name "$RESOURCE_GROUP" \
  --output table
```

# 🗁 Create an App Service Plan

An App Service plan defines the compute resources, pricing tier, and hosting capacity available to applications.

Create a Linux App Service plan:

```bash
az appservice plan create \
  --name "$PLAN_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --location "$LOCATION" \
  --is-linux \
  --sku "$SKU"
```

Common App Service plan tiers include:

| Tier | Typical use |
|---|---|
| Free (F1) | Experiments and limited testing |
| Basic (B1) | Small production workloads |
| Standard (S1) | Production applications requiring additional capabilities |
| Premium | More demanding workloads and advanced scaling requirements |

Available features and quotas vary by region and plan SKU. Confirm the current Azure pricing and feature availability before selecting a tier.

# 🗁 Create the Web App

Create the App Service using a supported Node.js runtime.

First, inspect available Linux runtime stacks:

```bash
az webapp list-runtimes \
  --os linux \
  --output table
```

Select a currently supported Node.js runtime from the results. For example, if the selected runtime is available:

```bash
NODE_VERSION="NODE|22-lts"
```

Create the web application:

```bash
az webapp create \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --plan "$PLAN_NAME" \
  --runtime "$NODE_VERSION"
```

Replace the example runtime with a version supported by the selected App Service environment.

# 🗁 Configure Application Settings

Configure the application environment:

```bash
az webapp config appsettings set \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --settings \
    NODE_ENV=production
```

Application settings are exposed to the application as environment variables.

For example, access the environment in Node.js:

```javascript
const environment = process.env.NODE_ENV;

console.log(`Environment: ${environment}`);
```

Do not store passwords, API keys, database credentials, or other sensitive values directly in source code or Git repositories.

For production secrets, prefer Azure Key Vault and managed identity.

# 🗁 Configure the Startup Command

For an application with a valid `package.json` and a `start` script, App Service can generally detect the startup configuration.

If automatic detection does not work, configure an explicit startup command:

```bash
az webapp config set \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --startup-file "npm start"
```

The startup command must match the actual application entry point and package scripts.

# 🗁 Deploy the Application

Build the deployment package from the project directory.

If the application has no build step and does not require dependencies, package the required application files:

```bash
zip -r app.zip . \
  -x "node_modules/*" \
     ".git/*" \
     "app.zip"
```

For applications with dependencies, include the package manifest and lockfile so the deployment environment can install the required production dependencies.

For example, a typical deployment package contains:

```text
azure-node-app/
├── package.json
├── package-lock.json
└── server.js
```

Deploy the ZIP package:

```bash
az webapp deploy \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --src-path app.zip \
  --type zip
```

The deployment process may take some time. Wait for the deployment command to complete before testing the application.

**Important:** ZIP deployment behavior depends on the App Service build configuration. For a deployment that requires server-side dependency installation, enable build automation before deployment:

```bash
az webapp config appsettings set \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --settings SCM_DO_BUILD_DURING_DEPLOYMENT=true
```

Deploy the ZIP package again after enabling build automation.

Do not package a development environment's `node_modules` directory as a substitute for a reproducible production dependency installation.

# 🗁 Open the Application

Retrieve the default hostname:

```bash
az webapp show \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --query defaultHostName \
  --output tsv
```

Open the application:

```text
https://APP_NAME.azurewebsites.net
```

Test it using curl:

```bash
curl "https://$APP_NAME.azurewebsites.net"
```

Test the health endpoint:

```bash
curl "https://$APP_NAME.azurewebsites.net/health"
```

Expected health response:

```json
{
  "status": "healthy"
}
```

# 🗁 Configure HTTPS and TLS

Azure App Service provides HTTPS for its default `azurewebsites.net` hostname.

For production applications:

* Use HTTPS for all public application traffic.
* Redirect HTTP requests to HTTPS.
* Use a custom domain when required.
* Configure a valid certificate for custom domains.
* Enable HTTPS-only access.

Enable HTTPS-only access:

```bash
az webapp update \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --https-only true
```

When using a custom domain, add and validate the required DNS records, associate the domain with the App Service, and configure an appropriate TLS certificate.

# 🗁 Configure Health Check

A health endpoint helps Azure determine whether an application instance is responding correctly.

The example application already exposes:

```text
/health
```

Configure the App Service health check path:

```bash
az webapp config set \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --generic-configurations '{"healthCheckPath":"/health"}'
```

The endpoint should return a successful HTTP status only when the application is ready to serve requests.

For applications that depend on databases or external services, define health-check behavior carefully. Avoid reporting healthy when essential application functionality is unavailable.

# 🗁 Configure Logging

Enable application logging:

```bash
az webapp log config \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --application-logging filesystem \
  --level information
```

Enable web server logging if required:

```bash
az webapp log config \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --web-server-logging filesystem
```

Stream logs:

```bash
az webapp log tail \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP"
```

Application logs are useful for investigating:

* Application startup failures.
* Runtime exceptions.
* Missing environment variables.
* Dependency installation errors.
* HTTP request failures.
* Database connection problems.

Avoid logging passwords, access tokens, personal information, or other sensitive data.

# 🗁 Configure Scaling

App Service supports scaling through its hosting plan.

**Scale up** increases the resources available to the App Service plan.

**Scale out** increases the number of application instances.

List the available App Service plans:

```bash
az appservice plan list \
  --resource-group "$RESOURCE_GROUP" \
  --output table
```

Change the plan SKU when required:

```bash
az appservice plan update \
  --name "$PLAN_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --sku S1
```

For plans that support manual scaling, adjust the instance count:

```bash
az appservice plan update \
  --name "$PLAN_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --number-of-workers 2
```

Autoscaling capabilities depend on the selected App Service plan and configuration. Configure scaling rules based on actual workload metrics rather than choosing instance counts arbitrarily.

# 🗁 Configure Managed Identity

Managed identity allows an Azure application to authenticate to supported Azure services without storing long-lived credentials in application configuration.

Enable a system-assigned managed identity:

```bash
az webapp identity assign \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP"
```

Retrieve the identity principal ID:

```bash
az webapp identity show \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --query principalId \
  --output tsv
```

Assign only the permissions required by the application.

For example, to grant access to a resource group using a suitable Azure role:

```bash
PRINCIPAL_ID=$(az webapp identity show \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --query principalId \
  --output tsv)

az role assignment create \
  --assignee "$PRINCIPAL_ID" \
  --role "Reader" \
  --scope "/subscriptions/SUBSCRIPTION_ID/resourceGroups/$RESOURCE_GROUP"
```

Replace `SUBSCRIPTION_ID` with the actual subscription ID.

The Reader role is an example of a limited permission. Use the appropriate role and resource scope for the service the application needs to access.

# 🗁 Configure Environment-Specific Settings

Keep development, staging, and production configuration separate.

Example settings:

```bash
az webapp config appsettings set \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --settings \
    NODE_ENV=production \
    LOG_LEVEL=info \
    APP_ENV=production
```

For database connections and external service credentials, use secure configuration sources such as Azure Key Vault.

Avoid committing environment-specific `.env` files to source control.

# 🗁 Deployment Workflow

The following diagram illustrates the basic deployment lifecycle.

```mermaid
flowchart TD
    A["Develop Node.js Application"]
    B["Run Local Tests"]
    C["Prepare Production Package"]
    D["Authenticate with Azure"]
    E["Create or Update App Service"]
    F["Deploy ZIP Package"]
    G["Application Starts"]
    H["Run Health Check"]
    I["Monitor Logs and Metrics"]
    J["Deployment Successful"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H -->|Healthy| I
    I --> J
    H -->|Unhealthy| K["Investigate and Fix"]
    K --> F
```

# 🗁 Troubleshooting

| Problem | Possible cause | Solution |
|---|---|---|
| Application returns HTTP 503 | Startup failure or unavailable application process | Inspect application logs and startup configuration |
| Application returns HTTP 500 | Runtime exception or configuration error | Review application logs and environment settings |
| Application returns HTTP 404 | Incorrect route or deployment content | Verify application routes and deployed files |
| Deployment fails | Invalid ZIP structure or build failure | Check deployment logs and package contents |
| Application cannot connect to database | Invalid credentials or network restrictions | Verify connection settings, firewall rules, and identity permissions |
| Dependencies are missing | Production dependencies were not installed | Deploy package manifests and enable build automation where appropriate |
| Application starts locally but not on Azure | Incorrect port binding or unsupported runtime | Use `process.env.PORT` and verify the selected runtime |
| Health check fails | Incorrect health endpoint or unsuccessful response | Verify the configured path and HTTP status |

View recent application logs:

```bash
az webapp log tail \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP"
```

Inspect App Service configuration:

```bash
az webapp config show \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP"
```

Inspect application settings:

```bash
az webapp config appsettings list \
  --name "$APP_NAME" \
  --resource-group "$RESOURCE_GROUP"
```

Application settings may contain sensitive values. Avoid sharing their output publicly.

# 🗁 Production Best Practices

* Use a currently supported Node.js LTS runtime.
* Use an appropriate App Service plan for the expected workload.
* Keep application source code in version control.
* Use a lockfile for reproducible dependency installation.
* Run tests before deployment.
* Use separate staging and production environments.
* Store secrets in Azure Key Vault.
* Use managed identity for supported Azure service authentication.
* Enable HTTPS-only access.
* Configure application health checks.
* Monitor application logs, metrics, and availability.
* Apply least-privilege access to Azure resources.
* Use deployment slots when supported by the selected plan and appropriate for the release workflow.
* Configure backups and recovery procedures according to application requirements.
* Review resource usage and cost regularly.

# 🗁 Clean Up Azure Resources

When the deployment is no longer needed, remove the resource group and its resources.

```bash
az group delete \
  --name "$RESOURCE_GROUP" \
  --yes \
  --no-wait
```

This operation deletes the resources contained in the resource group. Confirm that the group does not contain resources required by other applications before running it.

# 🗁 Deployment Checklist

* [ ] Node.js application runs locally.
* [ ] Application listens on the configured `PORT`.
* [ ] Production start script is configured.
* [ ] Azure CLI is installed and authenticated.
* [ ] Correct Azure subscription is selected.
* [ ] Resource group is created.
* [ ] Linux App Service plan is created.
* [ ] Supported Node.js runtime is selected.
* [ ] Web App is created successfully.
* [ ] Application settings are configured.
* [ ] Deployment package contains required files.
* [ ] ZIP deployment completes successfully.
* [ ] Application responds over HTTPS.
* [ ] Health endpoint returns a successful response.
* [ ] Logging is enabled and verified.
* [ ] Managed identity and permissions are configured where needed.
* [ ] Production security and monitoring requirements are reviewed.

# 🗁 Official Documentation

* Azure App Service overview: <https://learn.microsoft.com/azure/app-service/overview>
* Node.js on Azure App Service: <https://learn.microsoft.com/azure/app-service/quickstart-nodejs>
* Azure CLI reference: <https://learn.microsoft.com/cli/azure/>
* Deploy files to Azure App Service: <https://learn.microsoft.com/azure/app-service/deploy-zip>
* Configure App Service: <https://learn.microsoft.com/azure/app-service/configure-common>
* App Service monitoring: <https://learn.microsoft.com/azure/app-service/monitor-app-service>
* Managed identities for Azure resources: <https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview>

# 🗁 Summary

Azure App Service provides a managed hosting platform for Node.js applications. By preparing the application correctly, creating the required Azure resources, configuring runtime settings, and deploying a production package, you can publish a Node.js application without managing the underlying server infrastructure.

For production environments, combine deployment automation with managed identity, secure configuration, health checks, logging, monitoring, and an appropriate scaling strategy.
