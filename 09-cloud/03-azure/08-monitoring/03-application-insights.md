# Application Insights

Azure Application Insights is an application performance monitoring (APM) service built on Azure Monitor. It helps developers and operations teams understand how applications behave in production.

It collects application telemetry and provides tools for analyzing:

* HTTP request performance.
* Application response times.
* Exceptions and failures.
* Database and external service dependencies.
* Distributed request execution.
* Application availability.
* Application usage patterns.
* Performance bottlenecks.

Application Insights is particularly useful for web applications, APIs, microservices, and distributed cloud-native systems.

# 🗁 Why Application Insights Matters

Monitoring infrastructure alone does not provide enough information to understand application behavior.

For example, a virtual machine may report normal CPU utilization while an application running on it experiences slow API responses.

Application Insights provides application-level visibility that helps answer questions such as:

* Which API endpoints are slow?
* How many requests are failing?
* Which dependency is causing delays?
* Which application operation generates the most exceptions?
* How long does a user request take across multiple services?
* Is the application available from different locations?

It connects application telemetry with the broader Azure Monitor ecosystem.

# 🗁 Application Insights Architecture

Application Insights receives telemetry from instrumented applications and makes it available for analysis through Azure Monitor.

```mermaid id="7f6xkd"
flowchart TD
    A["Web Application"] --> B["Application Instrumentation"]
    C["Backend API"] --> B
    D["Microservices"] --> B

    B --> E["Application Telemetry"]
    E --> F["Application Insights"]
    F --> G["Azure Monitor"]

    G --> H["Metrics and Logs"]
    G --> I["Distributed Tracing"]
    G --> J["Alerts"]

    H --> K["Dashboards and Workbooks"]
    I --> K
    J --> L["Notifications and Automation"]
```

Application instrumentation can use the Azure Monitor OpenTelemetry distribution or supported language-specific Application Insights SDKs and agents.

# 🗁 Key Features

| Feature | Purpose |
|---|---|
| Application Map | Visualizes application components and dependencies |
| Live Metrics | Displays near-real-time application telemetry |
| Transaction Search | Searches individual requests, traces, and exceptions |
| Performance | Identifies slow operations and dependencies |
| Failures | Analyzes failed requests and exceptions |
| Availability Tests | Checks application availability from configured locations |
| Distributed Tracing | Tracks requests across services |
| Application Metrics | Measures application performance and behavior |
| Alerts | Detects application problems and triggers responses |

# 🗁 Application Instrumentation

Instrumentation is the process of collecting telemetry from application code and its dependencies.

Application Insights supports several instrumentation approaches.

### 🖆 Azure Monitor OpenTelemetry

OpenTelemetry provides a vendor-neutral standard for generating and exporting telemetry.

The Azure Monitor OpenTelemetry distribution integrates OpenTelemetry instrumentation with Azure Monitor.

It supports telemetry such as:

* Distributed traces.
* Metrics.
* Logs.

For new application instrumentation, OpenTelemetry is generally the preferred approach when supported by the application's language and framework.

### 🖆 Application Insights SDKs

Application Insights SDKs provide language-specific integration for collecting application telemetry.

Existing applications may already use an Application Insights SDK.

When maintaining an existing application, review its SDK version and migration guidance before changing instrumentation.

### 🖆 Automatic Instrumentation

Supported environments can use agents or automatic instrumentation to collect telemetry with limited code changes.

The available features depend on the runtime, hosting environment, and supported instrumentation method.

# 🗁 Application Insights Resource

An Application Insights resource is the Azure resource used to manage application monitoring data and configuration.

Modern Application Insights resources are commonly workspace-based.

A workspace-based Application Insights resource sends its telemetry to an associated Log Analytics workspace.

This provides integration with Azure Monitor Logs and KQL-based analysis.

```mermaid id="8m3e2q"
flowchart TD
    A["Instrumented Application"] --> B["Application Insights Resource"]
    B --> C["Log Analytics Workspace"]

    C --> D["Application Logs"]
    C --> E["Request Telemetry"]
    C --> F["Dependency Telemetry"]
    C --> G["Exception Telemetry"]

    D --> H["KQL Analysis"]
    E --> H
    F --> H
    G --> H
```

# 🗁 Creating an Application Insights Resource

You can create an Application Insights resource through the Azure portal or Azure CLI.

### 🖆 Step 1: Sign In

```bash
az login
```

### 🖆 Step 2: Set the Subscription

```bash
az account set \
  --subscription "<SUBSCRIPTION_ID>"
```

### 🖆 Step 3: Create a Log Analytics Workspace

```bash
az monitor log-analytics workspace create \
  --resource-group "<RESOURCE_GROUP>" \
  --workspace-name "app-monitoring-workspace" \
  --location "eastus"
```

### 🖆 Step 4: Retrieve the Workspace Resource ID

```bash
az monitor log-analytics workspace show \
  --resource-group "<RESOURCE_GROUP>" \
  --workspace-name "app-monitoring-workspace" \
  --query id \
  --output tsv
```

### 🖆 Step 5: Create Application Insights

```bash
az monitor app-insights component create \
  --app "web-application-insights" \
  --location "eastus" \
  --resource-group "<RESOURCE_GROUP>" \
  --workspace "<WORKSPACE_RESOURCE_ID>" \
  --application-type web
```

### 🖆 Step 6: Inspect the Resource

```bash
az monitor app-insights component show \
  --app "web-application-insights" \
  --resource-group "<RESOURCE_GROUP>" \
  --output json
```

The Azure CLI extension and command availability can depend on the installed CLI version. Install or update the relevant Application Insights extension if the command is unavailable.

# 🗁 Connection String

Application Insights uses a connection string to identify the telemetry ingestion destination and related configuration.

A connection string commonly contains information such as:

* Instrumentation key.
* Ingestion endpoint.
* Live Metrics endpoint.
* Application Insights resource identifier.

Example structure:

```text
InstrumentationKey=<INSTRUMENTATION_KEY>;
IngestionEndpoint=https://<REGION>.in.applicationinsights.azure.com/
```

Use the connection string provided by the Application Insights resource rather than constructing one manually.

### 🖆 Retrieve the Connection String

```bash
az monitor app-insights component show \
  --app "web-application-insights" \
  --resource-group "<RESOURCE_GROUP>" \
  --query connectionString \
  --output tsv
```

Connection strings should be managed as configuration values and protected appropriately.

Do not commit production telemetry configuration containing sensitive values to public repositories.

# 🗁 Application Insights with Node.js

Node.js applications can use the Azure Monitor OpenTelemetry distribution to export telemetry to Application Insights.

### 🖆 Install the Package

```bash
npm install @azure/monitor-opentelemetry
```

### 🖆 Configure Instrumentation

Create a telemetry initialization module.

```javascript
// instrumentation.js

const { useAzureMonitor } = require("@azure/monitor-opentelemetry");

useAzureMonitor({
  azureMonitorExporterOptions: {
    connectionString:
      process.env.APPLICATIONINSIGHTS_CONNECTION_STRING,
  },
});
```

Load the instrumentation before importing application modules that require instrumentation.

For example:

```javascript
// server.js

require("./instrumentation");

const express = require("express");

const app = express();

app.get("/", (req, res) => {
  res.json({
    message: "Application is running",
  });
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

Configure the connection string through the environment.

```bash
export APPLICATIONINSIGHTS_CONNECTION_STRING="<APPLICATION_INSIGHTS_CONNECTION_STRING>"
```

For production, use a secure configuration mechanism such as an application setting or a secret-management service.

The exact instrumentation coverage depends on the packages, frameworks, and libraries supported by the installed OpenTelemetry distribution.

# 🗁 Application Insights with Python

Python applications can use the Azure Monitor OpenTelemetry distribution.

### 🖆 Install the Package

```bash
pip install azure-monitor-opentelemetry
```

### 🖆 Configure Instrumentation

```python
# telemetry.py

from azure.monitor.opentelemetry import configure_azure_monitor

configure_azure_monitor()
```

Set the connection string through an environment variable.

```bash
export APPLICATIONINSIGHTS_CONNECTION_STRING="<APPLICATION_INSIGHTS_CONNECTION_STRING>"
```

### 🖆 Create a Flask Application

```python
# app.py

from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return {
        "message": "Application is running"
    }

if __name__ == "__main__":
    app.run(port=5000)
```

Initialize monitoring before importing the application and its dependencies:

```python
# run.py

import telemetry
from app import app

if __name__ == "__main__":
    app.run(port=5000)
```

The installed distribution automatically instruments supported libraries. Additional manual instrumentation may be required for custom operations or unsupported libraries.

# 🗁 Request Telemetry

Request telemetry records incoming application requests.

Typical information includes:

* Request name.
* HTTP method.
* URL.
* Response status code.
* Request duration.
* Success or failure status.
* Timestamp.

For a web API, request telemetry helps identify slow endpoints and unsuccessful operations.

Example:

```text
GET /api/users
Status: 200
Duration: 145 ms
Success: true
```

Request telemetry is useful for:

* API performance analysis.
* Response-time monitoring.
* Error-rate calculations.
* Identifying problematic endpoints.

# 🗁 Dependency Telemetry

Dependency telemetry records interactions between an application and external services.

Examples include:

* SQL databases.
* HTTP APIs.
* Redis.
* Storage services.
* Message brokers.

Suppose an API takes 2 seconds to respond. Dependency telemetry may reveal that a database query consumed 1.7 seconds.

```mermaid id="wq7g1d"
sequenceDiagram
    participant Client
    participant API
    participant DB as Database
    participant External as External API

    Client->>API: HTTP Request
    API->>DB: Database Query
    DB-->>API: Query Result
    API->>External: HTTP Request
    External-->>API: API Response
    API-->>Client: HTTP Response

    Note over API,DB: Dependency duration is recorded
    Note over API,External: External call duration is recorded
```

Dependency telemetry helps isolate performance problems outside the application itself.

# 🗁 Exception Telemetry

Exception telemetry records application errors and exceptions.

It helps developers understand:

* Which exceptions occur.
* How frequently they occur.
* Which operations generate them.
* Which application components are affected.
* Whether failures are associated with specific dependencies.

Example exception:

```javascript
app.get("/api/example", (req, res) => {
  try {
    throw new Error("Example application failure");
  } catch (error) {
    console.error(error);
    res.status(500).json({
      message: "Internal server error",
    });
  }
});
```

Supported instrumentation can capture unhandled exceptions and selected framework errors. Handled exceptions may require explicit exception recording or logging integration to appear in telemetry.

# 🗁 Custom Telemetry

Custom telemetry allows developers to record application-specific events, measurements, and operations.

Examples:

* User registration completed.
* Payment processing started.
* Order successfully created.
* Background job completed.
* Business transaction failed.

Custom telemetry can provide information that standard infrastructure and request monitoring cannot capture.

Use meaningful event names and structured properties.

Avoid including passwords, access tokens, payment credentials, or unnecessary personal information in telemetry.

# 🗁 Application Map

Application Map provides a visual representation of an application's components and their dependencies.

It helps identify:

* Application services.
* Incoming and outgoing requests.
* External dependencies.
* Failed components.
* Performance bottlenecks.

```mermaid id="t9cdw5"
flowchart TD
    A["Frontend"] --> B["API Gateway"]
    B --> C["User Service"]
    B --> D["Order Service"]
    D --> E["Payment Service"]
    D --> F["Database"]
    C --> F

    style E fill:#f9d6d5,stroke:#b42318,color:#000
```

The actual Application Map is generated from collected telemetry and supported dependency relationships. The diagram above is an illustrative application architecture.

# 🗁 Live Metrics

Live Metrics provides near-real-time visibility into application telemetry.

It can display information such as:

* Incoming request rates.
* Failed requests.
* Outgoing dependency calls.
* Response times.
* Server and application performance indicators.

Live Metrics is useful during:

* Production deployments.
* Incident investigations.
* Load testing.
* Performance troubleshooting.

Live Metrics uses a separate streaming experience from ordinary historical telemetry analysis. Its availability depends on instrumentation and supported application environments.

# 🗁 Transaction Search

Transaction Search helps developers investigate individual telemetry records.

You can search and inspect:

* Requests.
* Dependencies.
* Exceptions.
* Traces.
* Custom events.

A developer can select a failed request and examine related telemetry to understand the complete operation.

This is particularly useful for debugging a specific user request or production incident.

# 🗁 Performance Monitoring

Application Insights Performance provides tools for analyzing application response times and dependency execution.

Common investigation targets include:

* Slow API endpoints.
* Expensive database operations.
* Long-running external HTTP requests.
* Background processing delays.
* High-frequency operations.

A typical investigation workflow is:

1. Open the Application Insights resource.
2. Select Performance.
3. Identify operations with high duration.
4. Inspect related dependencies.
5. Review associated traces and exceptions.
6. Determine the source of the bottleneck.

# 🗁 Failure Monitoring

Failure monitoring helps identify application errors and unsuccessful requests.

Important indicators include:

* Failed request count.
* Failure percentage.
* Exception frequency.
* Dependency failure rate.
* HTTP response status codes.

For example, repeated HTTP 500 responses may indicate an application failure, while HTTP 502 or 503 responses may indicate an upstream service or availability issue.

Correlate request failures with dependency telemetry and application traces to identify the root cause.

# 🗁 Availability Tests

Availability tests check whether an application endpoint is accessible and responding correctly.

They can help detect:

* Application downtime.
* Unexpected HTTP status codes.
* Excessive response times.
* Endpoint connectivity problems.
* Failures from different test locations.

Availability tests can be configured through the Application Insights experience in Azure Monitor.

The supported test types and configuration options depend on the current platform capabilities.

### 🖆 Availability Monitoring Workflow

```mermaid id="y1xb7d"
flowchart TD
    A["Configured Test"] --> B["Test Location"]
    B --> C["Send HTTP Request"]
    C --> D["Evaluate Response"]
    D --> E{"Test Successful?"}
    E -->|Yes| F["Record Availability"]
    E -->|No| G["Record Failure"]
    G --> H["Alert Evaluation"]
    H --> I["Notification"]
```

Availability testing should validate meaningful application behavior, not merely whether a server accepts a network connection.

# 🗁 Distributed Tracing

Distributed tracing follows a request as it moves through different services.

It uses trace and span information to establish relationships between operations.

Important concepts:

| Concept | Description |
|---|---|
| Trace | Represents a complete distributed operation |
| Span | Represents an individual operation within a trace |
| Trace ID | Identifies the complete trace |
| Span ID | Identifies an individual span |
| Parent Span ID | Identifies the parent operation |
| Duration | Time spent performing an operation |

Example:

```mermaid id="r5tw0d"
flowchart TD
    A["Incoming HTTP Request"] --> B["API Span"]
    B --> C["Authentication Span"]
    B --> D["Database Span"]
    B --> E["Payment Service Span"]

    C --> F["Trace Result"]
    D --> F
    E --> F
```

Distributed tracing makes it easier to understand complex request execution across microservices.

# 🗁 Sampling

Sampling controls how much telemetry is collected and retained.

Applications with high request volumes can generate large amounts of telemetry.

Collecting every telemetry record may increase ingestion costs and make analysis more difficult.

Sampling reduces telemetry volume while retaining representative information.

Common approaches include:

* Adaptive sampling.
* Fixed-rate sampling.
* Sampling configured at the instrumentation or exporter level.

Sampling should preserve trace correlation where possible so that related operations remain useful during investigation.

Critical business and security events may require separate handling to ensure they are not unintentionally excluded by telemetry sampling.

# 🗁 Application Insights Alerts

Application Insights telemetry can be used with Azure Monitor alert rules.

Examples include:

* Application failure rate exceeds a threshold.
* Request duration becomes unusually high.
* Availability tests fail.
* Exception count increases.
* Dependency failures exceed an acceptable level.

Alerts can use supported metric conditions or log search queries.

```mermaid id="lq0m8b"
flowchart TD
    A["Application Telemetry"] --> B["Azure Monitor"]
    B --> C["Metric Alert"]
    B --> D["Log Search Alert"]

    C --> E["Alert Evaluation"]
    D --> E

    E --> F{"Condition Met?"}
    F -->|No| G["Continue Monitoring"]
    F -->|Yes| H["Action Group"]
    H --> I["Notify Operations Team"]
```

Choose thresholds based on application behavior and service-level objectives rather than arbitrary values.

# 🗁 KQL Queries for Application Insights

Application Insights data can be analyzed using Kusto Query Language.

Workspace-based Application Insights commonly uses tables such as:

* `AppRequests`
* `AppDependencies`
* `AppExceptions`
* `AppTraces`
* `AppEvents`
* `AppMetrics`

The exact available tables depend on the telemetry configuration and ingestion model.

### 🖆 Find Recent Requests

```kusto
AppRequests
| where TimeGenerated > ago(1h)
| project TimeGenerated, Name, Url, ResultCode, DurationMs, Success
| order by TimeGenerated desc
```

### 🖆 Calculate Average Request Duration

```kusto
AppRequests
| where TimeGenerated > ago(24h)
| summarize AverageDuration = avg(DurationMs) by bin(TimeGenerated, 1h)
| order by TimeGenerated asc
```

### 🖆 Find Failed Requests

```kusto
AppRequests
| where TimeGenerated > ago(24h)
| where Success == false
| project TimeGenerated, Name, Url, ResultCode, DurationMs
| order by TimeGenerated desc
```

### 🖆 Analyze Request Failure Percentage

```kusto
AppRequests
| where TimeGenerated > ago(24h)
| summarize
    TotalRequests = count(),
    FailedRequests = countif(Success == false)
| extend FailurePercentage =
    round(100.0 * FailedRequests / TotalRequests, 2)
```

### 🖆 Find Slow Dependencies

```kusto
AppDependencies
| where TimeGenerated > ago(24h)
| where DurationMs > 1000
| project TimeGenerated, Name, Target, Type, DurationMs, Success
| order by DurationMs desc
```

### 🖆 Analyze Exceptions

```kusto
AppExceptions
| where TimeGenerated > ago(24h)
| summarize ExceptionCount = count() by Type
| order by ExceptionCount desc
```

### 🖆 Analyze Application Traces

```kusto
AppTraces
| where TimeGenerated > ago(1h)
| project TimeGenerated, SeverityLevel, Message
| order by TimeGenerated desc
```

# 🗁 Application Insights in Production

Production monitoring requires more than simply enabling telemetry collection.

Recommended practices include:

* Instrument all important application entry points.
* Monitor request latency and failure rates.
* Track external dependencies.
* Configure meaningful distributed tracing.
* Use sampling to manage telemetry volume.
* Create alerts for critical application failures.
* Protect telemetry from sensitive data exposure.
* Use environment-specific configuration.
* Monitor application availability from relevant locations.
* Correlate application telemetry with infrastructure metrics.
* Review ingestion volume and retention costs.

# 🗁 Security and Privacy

Application telemetry can contain sensitive information if applications record request details or user-provided data.

Follow these practices:

* Never log passwords or authentication tokens.
* Avoid recording complete payment details.
* Exclude unnecessary personal information.
* Review custom telemetry properties.
* Restrict access to Application Insights and its workspace.
* Use managed identities where supported.
* Protect connection strings and application configuration.
* Apply appropriate retention and access policies.
* Review telemetry collection behavior before production deployment.

# 🗁 Practical Lab: Monitor a Node.js API

This lab demonstrates how to instrument a basic Node.js API with Azure Monitor OpenTelemetry.

### 🖆 Prerequisites

* Node.js installed.
* An Azure subscription.
* An Application Insights resource.
* An Application Insights connection string.

### 🖆 Step 1: Create a Project

```bash
mkdir application-insights-lab
cd application-insights-lab

npm init -y
```

### 🖆 Step 2: Install Dependencies

```bash
npm install express @azure/monitor-opentelemetry
```

### 🖆 Step 3: Configure Telemetry

Create `instrumentation.js`.

```javascript
const {
  useAzureMonitor,
} = require("@azure/monitor-opentelemetry");

useAzureMonitor({
  azureMonitorExporterOptions: {
    connectionString:
      process.env.APPLICATIONINSIGHTS_CONNECTION_STRING,
  },
});
```

### 🖆 Step 4: Create the API

Create `server.js`.

```javascript
require("./instrumentation");

const express = require("express");

const app = express();

app.use(express.json());

app.get("/", (req, res) => {
  res.json({
    message: "Application is running",
  });
});

app.get("/api/users", (req, res) => {
  res.json([
    {
      id: 1,
      name: "Alice",
    },
    {
      id: 2,
      name: "Bob",
    },
  ]);
});

app.get("/api/error", (req, res) => {
  res.status(500).json({
    message: "Simulated application error",
  });
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

### 🖆 Step 5: Configure the Connection String

Linux or macOS:

```bash
export APPLICATIONINSIGHTS_CONNECTION_STRING="<CONNECTION_STRING>"
```

PowerShell:

```powershell
$env:APPLICATIONINSIGHTS_CONNECTION_STRING = "<CONNECTION_STRING>"
```

### 🖆 Step 6: Start the Application

```bash
node server.js
```

### 🖆 Step 7: Generate Requests

Open the following endpoints:

```text
http://localhost:3000/
http://localhost:3000/api/users
http://localhost:3000/api/error
```

### 🖆 Step 8: Review Telemetry

1. Open the Application Insights resource.
2. Inspect Live Metrics.
3. Open Transaction Search.
4. Review incoming requests.
5. Inspect failures and related telemetry.
6. Use Logs to query the collected records.

Telemetry ingestion may take some time, and the exact records depend on supported instrumentation and sampling configuration.

# 🗁 Troubleshooting

### 🖆 No Telemetry Appears

Possible causes:

* The connection string is incorrect.
* The environment variable is missing.
* Instrumentation initializes after application modules are loaded.
* The exporter cannot reach the ingestion endpoint.
* The application is using unsupported instrumentation.
* Telemetry is filtered or sampled.
* Data ingestion has not completed.

Investigation:

1. Verify the Application Insights connection string.
2. Confirm the environment variable is available to the application.
3. Initialize instrumentation before importing application dependencies.
4. Check application startup logs.
5. Verify outbound connectivity to the ingestion endpoint.
6. Inspect the Application Insights resource and workspace configuration.

### 🖆 Requests Are Missing

Possible causes:

* The web framework is not automatically instrumented.
* The instrumentation package is not compatible with the application.
* The HTTP server starts before telemetry initialization.
* Sampling or filtering excludes the records.

Investigation:

1. Confirm the framework's instrumentation support.
2. Review the OpenTelemetry package configuration.
3. Initialize telemetry before importing the framework.
4. Check whether request spans are being created.

### 🖆 Dependency Telemetry Is Missing

Possible causes:

* The dependency library is unsupported.
* Instrumentation for the library is unavailable.
* The dependency operation uses an unsupported communication method.
* Telemetry collection is filtered.

Investigation:

1. Identify the library used to access the dependency.
2. Verify its instrumentation support.
3. Confirm that the dependency operation creates a span.
4. Add manual instrumentation when necessary.

### 🖆 Application Performance Is Slow

Possible causes:

* Expensive database queries.
* Slow external APIs.
* Excessive synchronous processing.
* Inefficient application code.
* Network latency.
* Resource saturation.

Investigation:

1. Review request duration.
2. Identify the slowest operations.
3. Inspect dependency durations.
4. Review distributed traces.
5. Correlate application telemetry with infrastructure metrics.
6. Optimize the identified bottleneck.

# 🗁 Best Practices

* Prefer supported OpenTelemetry instrumentation for new applications.
* Initialize instrumentation before loading application dependencies.
* Monitor requests, dependencies, and exceptions.
* Use distributed tracing across microservices.
* Create alerts around meaningful service-level objectives.
* Use sampling to control telemetry ingestion volume.
* Avoid collecting unnecessary sensitive information.
* Use structured logging and meaningful telemetry names.
* Correlate application performance with infrastructure health.
* Validate telemetry collection during deployment.
* Review ingestion volume and retention settings.
* Maintain separate monitoring configurations for development, staging, and production.

# 🗁 Knowledge Check

1. What is Azure Application Insights?
2. How does Application Insights relate to Azure Monitor?
3. What is application instrumentation?
4. What is the purpose of the Azure Monitor OpenTelemetry distribution?
5. What is a connection string?
6. What information does request telemetry provide?
7. What is dependency telemetry?
8. How does Application Map help developers?
9. What is distributed tracing?
10. What is the purpose of sampling?
11. How can availability tests detect application problems?
12. Which KQL tables commonly contain request and exception telemetry?
13. Why should telemetry avoid sensitive information?
14. How can Application Insights help identify slow database operations?

# 🗁 Summary

Azure Application Insights provides application performance monitoring and observability capabilities through Azure Monitor.

It collects requests, dependencies, exceptions, traces, and other application telemetry.

Its features include Application Map, Live Metrics, Transaction Search, Performance analysis, Failure analysis, Availability Tests, distributed tracing, and alert integration.

By combining application telemetry with infrastructure monitoring and centralized log analysis, developers and operations teams can identify problems, understand application behavior, and improve production reliability.
