# Azure App Service

Azure App Service is a fully managed Platform as a Service (PaaS) offering that allows developers to build, deploy, and host web applications, REST APIs, and mobile application backends without managing the underlying server infrastructure.

It supports multiple programming languages, application frameworks, deployment methods, and hosting configurations.

Azure App Service is commonly used for:

* Hosting websites and web applications.
* Deploying RESTful APIs.
* Running backend services.
* Hosting Node.js, Python, Java, PHP, and .NET applications.
* Integrating applications with CI/CD pipelines.
* Scaling web applications based on demand.
* Connecting applications to Azure databases and other services.

# 🗁 What Is Azure App Service?

Azure App Service provides a managed application hosting environment.

Developers deploy application code or containers, configure application settings, and manage application behavior while Azure handles much of the underlying infrastructure.

```mermaid id="q5p1ha"
flowchart TB
    Developer["Developer"]
    CI["CI/CD Pipeline"]
    AppService["Azure App Service"]
    Runtime["Application Runtime"]
    App["Web Application or API"]
    Users["Application Users"]
    Monitor["Azure Monitor"]

    Developer --> CI
    CI --> AppService
    AppService --> Runtime
    Runtime --> App
    Users --> App
    App --> Monitor
```

# 🗁 Platform as a Service

Azure App Service follows the PaaS model.

The platform manages infrastructure and application hosting capabilities, allowing developers to focus primarily on application development and configuration.

| Responsibility | Azure | Customer |
|---|---|---|
| Physical infrastructure | Managed | No |
| Host operating system | Managed | No |
| Web server infrastructure | Managed | Configuration as needed |
| Runtime platform | Managed platform | Runtime and framework compatibility |
| Application code | Hosting support | Responsible |
| Application configuration | Platform capabilities | Responsible |
| Application data | Platform capabilities | Responsible |
| Application security | Platform capabilities | Responsible |

The customer remains responsible for application security, authentication, authorization, data protection, and secure configuration.

# 🗁 Azure App Service Plans

An App Service Plan defines the compute resources and hosting environment used by App Service applications.

It determines:

* Operating system.
* Region.
* VM instance size.
* Number of instances.
* Available pricing tier.
* Scaling capabilities.
* Supported hosting features.

Multiple App Service applications can share the same App Service Plan.

```mermaid id="0c2w8e"
flowchart TB
    Plan["App Service Plan"]
    Web1["Web App 1"]
    Web2["Web App 2"]
    API["REST API"]
    Runtime["Shared Compute Resources"]

    Plan --> Runtime
    Runtime --> Web1
    Runtime --> Web2
    Runtime --> API
```

Applications sharing a plan also share its allocated compute resources. A resource-intensive application can therefore affect the performance of other applications in the same plan.

# 🗁 App Service Pricing Tiers

Azure App Service offers different pricing tiers with different capabilities.

| Tier | Typical purpose |
|---|---|
| Free (F1) | Learning and experimentation |
| Shared (D1) | Shared hosting workloads |
| Basic (B1, B2, B3) | Basic production workloads |
| Standard (S1, S2, S3) | Production applications |
| Premium (P*) | Higher-performance production workloads |
| Isolated (I*) | Dedicated and isolated hosting environments |

Capabilities vary by operating system, region, and current platform offering.

For production workloads, select a tier based on resource requirements, scaling needs, networking features, availability, and operational requirements.

# 🗁 Supported Application Stacks

Azure App Service supports several application technologies.

Common examples include:

| Technology | Application type |
|---|---|
| Node.js | JavaScript and TypeScript applications |
| .NET | ASP.NET Core and .NET applications |
| Java | Spring Boot and Java web applications |
| Python | Django, Flask, and FastAPI |
| PHP | PHP websites and applications |
| Ruby | Ruby web applications |
| Custom containers | Containerized application workloads |

Runtime versions and operating system support depend on the selected App Service configuration.

# 🗁 Web Apps

Azure Web Apps provide managed hosting for websites and web applications.

Common use cases include:

* Corporate websites.
* E-commerce platforms.
* Content management systems.
* Customer portals.
* SaaS applications.
* Internal business applications.

A Web App can run on Windows or Linux hosting environments, depending on the selected plan and configuration.

# 🗁 API Apps

Azure App Service can host REST APIs and backend services.

Typical API workloads include:

* Authentication APIs.
* Product APIs.
* User management APIs.
* Payment integration APIs.
* Microservice endpoints.
* Mobile application backends.

An API hosted in App Service can communicate with databases, message queues, and other Azure services.

# 🗁 Mobile App Backends

App Service can also host backend services used by mobile applications.

Common responsibilities include:

* User authentication.
* Data synchronization.
* Business logic.
* API communication.
* File uploads.
* Integration with external services.

Mobile clients communicate with backend APIs over HTTPS.

# 🗁 Deployment Architecture

Azure App Service supports several deployment approaches.

```mermaid id="d62t4m"
flowchart TD
    Developer["Developer"]
    Git["Git Repository"]
    Pipeline["CI/CD Pipeline"]
    Artifact["Build Artifact"]
    AppService["Azure App Service"]
    App["Running Application"]
    Users["Users"]

    Developer --> Git
    Git --> Pipeline
    Pipeline --> Artifact
    Artifact --> AppService
    AppService --> App
    Users --> App
```

Common deployment methods include:

* Azure CLI.
* Azure Portal.
* Visual Studio.
* GitHub Actions.
* Azure DevOps.
* ZIP deployment.
* FTP or FTPS where supported.
* Container image deployment.

For production systems, CI/CD pipelines are generally preferable to manual deployment.

# 🗁 Creating an App Service Plan

Authenticate using Azure CLI:

```bash id="j7c0pe"
az login
```

Create a resource group:

```bash id="l3r4na"
az group create \
  --name rg-appservice-lab \
  --location eastus
```

Create a Linux App Service Plan:

```bash id="p0e7hm"
az appservice plan create \
  --resource-group rg-appservice-lab \
  --name asp-web-lab \
  --location eastus \
  --sku B1 \
  --is-linux
```

Inspect the plan:

```bash id="4t9xkp"
az appservice plan show \
  --resource-group rg-appservice-lab \
  --name asp-web-lab \
  --output table
```

# 🗁 Creating a Web App

Create a Node.js Web App:

```bash id="q2x7vf"
az webapp create \
  --resource-group rg-appservice-lab \
  --plan asp-web-lab \
  --name unique-webapp-name-12345 \
  --runtime "NODE:22-lts"
```

The application name must be globally unique because the default hostname uses the Azure App Service domain.

The runtime must be supported by the selected operating system and App Service environment.

Inspect the Web App:

```bash id="a3m9kd"
az webapp show \
  --resource-group rg-appservice-lab \
  --name unique-webapp-name-12345 \
  --output json
```

Retrieve the default hostname:

```bash id="x5w2bc"
az webapp show \
  --resource-group rg-appservice-lab \
  --name unique-webapp-name-12345 \
  --query defaultHostName \
  --output tsv
```

The application is generally accessible through:

```text id="r7m3yn"
https://APP_NAME.azurewebsites.net
```

# 🗁 Deploying Application Code

Azure App Service supports deployment through ZIP packages and CI/CD systems.

For example, package a Node.js application:

```bash id="v9x2jd"
zip -r app.zip . \
  -x "node_modules/*" ".git/*"
```

Deploy the package:

```bash id="c6k4qp"
az webapp deploy \
  --resource-group rg-appservice-lab \
  --name unique-webapp-name-12345 \
  --src-path app.zip \
  --type zip
```

The application package should contain the required application files and deployment configuration.

For production Node.js applications, configure the appropriate build and startup behavior for the selected hosting environment.

# 🗁 Application Configuration

App Service supports application settings and connection strings.

Application settings are exposed to the application as environment variables.

Set an application setting:

```bash id="h8f2wm"
az webapp config appsettings set \
  --resource-group rg-appservice-lab \
  --name unique-webapp-name-12345 \
  --settings NODE_ENV=production
```

Add another setting:

```bash id="z4n6bk"
az webapp config appsettings set \
  --resource-group rg-appservice-lab \
  --name unique-webapp-name-12345 \
  --settings LOG_LEVEL=info
```

List application settings:

```bash id="p1q7vx"
az webapp config appsettings list \
  --resource-group rg-appservice-lab \
  --name unique-webapp-name-12345 \
  --output table
```

Avoid storing sensitive credentials directly in application settings when a managed identity and Azure Key Vault integration can be used.

# 🗁 Environment Variables

Applications commonly use environment variables to separate configuration from source code.

Example Node.js configuration:

```javascript
const config = {
  environment: process.env.NODE_ENV || "development",
  port: process.env.PORT || 3000,
  logLevel: process.env.LOG_LEVEL || "info"
};

export default config;
```

The same application code can run in development, staging, and production environments with different settings.

# 🗁 Custom Domains

Azure App Service supports custom domain names.

For example:

```text
www.example.com
api.example.com
```

A typical custom-domain setup involves:

1. Owning or registering the domain.
2. Configuring the required DNS records.
3. Verifying domain ownership.
4. Adding the custom domain to App Service.
5. Configuring an appropriate TLS certificate.
6. Testing HTTPS connectivity.

Custom domains and certificate capabilities depend on the selected App Service plan and configuration.

# 🗁 HTTPS and TLS

HTTPS protects communication between clients and applications.

Azure App Service supports HTTPS endpoints and managed certificate options for supported configurations.

Security practices include:

* Enforcing HTTPS.
* Using valid TLS certificates.
* Disabling outdated TLS versions where configurable.
* Avoiding insecure mixed-content resources.
* Redirecting HTTP traffic to HTTPS.
* Protecting application secrets.

# 🗁 Deployment Slots

Deployment slots provide separate application environments associated with an App Service application.

For example:

* Production.
* Staging.
* Testing.

A common workflow is to deploy a new version to a staging slot, validate it, and then swap it with production.

```mermaid id="z6q2vk"
flowchart TD
    Developer["Developer"]
    Deployment["Deploy New Version"]
    Staging["Staging Slot"]
    Testing["Validation and Testing"]
    Swap["Slot Swap"]
    Production["Production Slot"]
    Users["Application Users"]

    Developer --> Deployment
    Deployment --> Staging
    Staging --> Testing
    Testing --> Swap
    Swap --> Production
    Users --> Production
```

Deployment slots help reduce deployment downtime and support safer release strategies.

Slot availability depends on the selected App Service plan.

# 🗁 Scaling App Service

App Service supports two primary scaling approaches.

**Scale up**

Scale up changes the App Service Plan to a higher or lower pricing tier.

This changes the available compute capabilities and platform features.

**Scale out**

Scale out changes the number of application instances.

For example:

```text id="k4w8mj"
Current instances: 2
Target instances: 4
```

More instances provide additional application capacity.

Scaling can be performed manually or automatically, depending on the selected plan and supported configuration.

# 🗁 Autoscaling

Autoscaling adjusts application capacity according to workload demand.

Possible scaling metrics include:

* CPU utilization.
* Memory utilization.
* HTTP request volume.
* Application-specific metrics.
* Other supported Azure Monitor metrics.

A simplified policy might be:

```text id="n2v5hc"
Minimum instances: 2
Maximum instances: 8

Scale out:
  CPU > 70%
  Increase by 1 instance

Scale in:
  CPU < 30%
  Decrease by 1 instance
```

Actual autoscaling rules should include evaluation periods, cooldown periods, and appropriate workload thresholds.

# 🗁 Managed Identity

Managed identities allow App Service applications to authenticate to supported Azure services without storing credentials in application code.

For example, an application can use a managed identity to access Azure Key Vault.

Enable a system-assigned identity:

```bash id="e1x9wp"
az webapp identity assign \
  --resource-group rg-appservice-lab \
  --name unique-webapp-name-12345
```

Inspect the identity:

```bash id="u5m2fz"
az webapp identity show \
  --resource-group rg-appservice-lab \
  --name unique-webapp-name-12345 \
  --output json
```

The identity must receive the appropriate permissions on the target resource.

# 🗁 Connecting to Azure Databases

An App Service application can connect to Azure database services.

Common integrations include:

* Azure SQL Database.
* Azure Database for PostgreSQL.
* Azure Database for MySQL.
* Azure Cosmos DB.

```mermaid id="h4k9qd"
flowchart TB
    Users["Application Users"]
    App["Azure App Service"]
    Identity["Managed Identity"]
    KeyVault["Azure Key Vault"]
    Database["Azure Database"]

    Users --> App
    App --> Identity
    Identity --> KeyVault
    App --> Database
```

Applications should use secure authentication, encrypted connections, and appropriately restricted database network access.

# 🗁 Monitoring and Logging

Azure App Service integrates with Azure Monitor and Application Insights.

Monitoring capabilities include:

* HTTP request metrics.
* Response time.
* Failed requests.
* Application exceptions.
* Application logs.
* Resource utilization.
* Deployment diagnostics.

Application Insights provides application performance monitoring and distributed tracing capabilities.

A useful monitoring workflow is:

1. Collect application telemetry.
2. Review request performance.
3. Investigate exceptions.
4. Identify dependency failures.
5. Configure alerts.
6. Improve application reliability.

# 🗁 App Service Security Best Practices

* Enforce HTTPS.
* Use managed identities.
* Store secrets in Azure Key Vault.
* Restrict inbound network access where appropriate.
* Configure authentication and authorization.
* Keep application dependencies updated.
* Use secure deployment pipelines.
* Separate staging and production environments.
* Enable diagnostic logging.
* Monitor failed requests and application exceptions.
* Apply least-privilege access controls.
* Review custom domain and TLS configuration.

# 🗁 Common Troubleshooting

| Problem | Possible cause | Investigation |
|---|---|---|
| Application does not start | Startup configuration error | Inspect application logs |
| HTTP 500 error | Application exception | Review Application Insights |
| HTTP 403 error | Access restrictions or authorization | Inspect authentication and networking |
| HTTP 502 or 503 error | Application unavailable or overloaded | Inspect runtime and health |
| Deployment fails | Invalid package or build configuration | Review deployment logs |
| Database connection fails | Credentials, DNS, or network configuration | Verify connectivity and identity |
| Slow response time | Resource constraints or application bottleneck | Review performance metrics |

Inspect Web App status:

```bash id="w6t2pn"
az webapp show \
  --resource-group rg-appservice-lab \
  --name unique-webapp-name-12345 \
  --query state \
  --output tsv
```

Inspect application logs:

```bash id="b3r7mx"
az webapp log tail \
  --resource-group rg-appservice-lab \
  --name unique-webapp-name-12345
```

Review deployment history:

```bash id="f9k2qd"
az webapp log deployment list \
  --resource-group rg-appservice-lab \
  --name unique-webapp-name-12345
```

# 🗁 Practical Lab

**Objective:** Create an App Service Plan, deploy a Web App, configure application settings, and inspect its runtime.

**Step 1: Create a resource group**

```bash id="j2p7xc"
az group create \
  --name rg-appservice-practice \
  --location eastus
```

**Step 2: Create an App Service Plan**

```bash id="m5v8qn"
az appservice plan create \
  --resource-group rg-appservice-practice \
  --name asp-practice \
  --location eastus \
  --sku B1 \
  --is-linux
```

**Step 3: Create a Web App**

Replace the application name with a globally unique name.

```bash id="c8w3kf"
az webapp create \
  --resource-group rg-appservice-practice \
  --plan asp-practice \
  --name unique-practice-app-12345 \
  --runtime "NODE:22-lts"
```

**Step 4: Configure application settings**

```bash id="q1n6vd"
az webapp config appsettings set \
  --resource-group rg-appservice-practice \
  --name unique-practice-app-12345 \
  --settings NODE_ENV=production
```

**Step 5: Retrieve the application URL**

```bash id="t4z9hx"
az webapp show \
  --resource-group rg-appservice-practice \
  --name unique-practice-app-12345 \
  --query defaultHostName \
  --output tsv
```

**Step 6: Enable managed identity**

```bash id="v7p2mw"
az webapp identity assign \
  --resource-group rg-appservice-practice \
  --name unique-practice-app-12345
```

**Step 7: Inspect application status**

```bash id="x3k8qn"
az webapp show \
  --resource-group rg-appservice-practice \
  --name unique-practice-app-12345 \
  --output table
```

**Step 8: Delete the lab resources**

```bash id="z6m1vf"
az group delete \
  --name rg-appservice-practice \
  --yes \
  --no-wait
```

# 🗁 Knowledge Check

1. What is Azure App Service?
2. How does PaaS differ from IaaS?
3. What is an App Service Plan?
4. Can multiple Web Apps share one App Service Plan?
5. What is the difference between scaling up and scaling out?
6. What are deployment slots?
7. How does managed identity improve application security?
8. Why should applications use environment variables for configuration?
9. What is the role of Application Insights?
10. When would App Service be more suitable than hosting an application on a virtual machine?

# 🗁 Official Documentation

* [Azure App Service Overview](https://learn.microsoft.com/azure/app-service/overview)
* [App Service Plans](https://learn.microsoft.com/azure/app-service/overview-hosting-plans)
* [Create a Web App](https://learn.microsoft.com/azure/app-service/quickstart-create-web-app)
* [Deploy to App Service](https://learn.microsoft.com/azure/app-service/deploy-best-practices)
* [Deployment Slots](https://learn.microsoft.com/azure/app-service/deploy-staging-slots)
* [App Service Configuration](https://learn.microsoft.com/azure/app-service/configure-common)
* [Managed Identity in App Service](https://learn.microsoft.com/azure/app-service/overview-managed-identity)
* [App Service Monitoring](https://learn.microsoft.com/azure/app-service/monitor-app-service)
