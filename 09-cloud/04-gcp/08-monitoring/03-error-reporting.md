# Google Cloud Error Reporting

Google Cloud Error Reporting is a Google Cloud observability service that identifies, groups, and tracks errors occurring in applications and services.

It helps developers detect application failures, investigate recurring exceptions, identify affected services, and understand error trends without manually searching through large volumes of log entries.

Error Reporting integrates with Cloud Logging and Cloud Monitoring. It can automatically identify supported exceptions from application logs and organize similar errors into error groups.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Cloud Error Reporting.
* Explain error groups and error events.
* Understand how Error Reporting integrates with Cloud Logging.
* Identify supported application errors.
* View and investigate reported errors.
* Understand stack traces and exception metadata.
* Configure error notifications.
* Integrate Error Reporting into applications.
* Understand Error Reporting APIs.
* Troubleshoot missing or incorrectly grouped errors.
* Apply application error-monitoring best practices.

# 🗁 What Is Google Cloud Error Reporting?

Google Cloud Error Reporting is a managed service for detecting and analyzing application errors.

It collects supported error information from application logs and other supported integrations, groups similar errors, and presents them through a centralized interface.

For example, consider an application that repeatedly encounters this exception:

```text
TypeError: Cannot read properties of undefined
    at getUser (/app/services/user.js:25:18)
    at processRequest (/app/controllers/user.js:42:12)
```

Instead of requiring an engineer to search every log entry manually, Error Reporting can identify similar occurrences and group them together.

This helps teams understand:

* Which errors are occurring.
* How frequently errors occur.
* Which services are affected.
* Whether an error is recurring.
* Where an exception originated.
* Whether a problem is increasing or decreasing.

# 🗁 Error Reporting Architecture

Error Reporting works with application logs and supported error-reporting integrations.

```mermaid
flowchart TD
    A["Application"] --> B["Exception Occurs"]
    B --> C["Structured or Supported Error Log"]
    C --> D["Cloud Logging"]
    D --> E["Error Reporting"]
    E --> F["Error Grouping"]
    F --> G["Error Reporting Dashboard"]
    F --> H["Error Notifications"]
    G --> I["Developer Investigation"]
    I --> J["Fix and Deploy"]
```

The application produces error information, Cloud Logging receives supported log entries, and Error Reporting analyzes them to identify and group errors.

Applications can also report errors through supported APIs and integrations.

# 🗁 Error Reporting Components

| Component | Purpose |
|---|---|
| Error event | An individual occurrence of an application error |
| Error group | A collection of similar error events |
| Stack trace | Shows the sequence of function calls leading to an exception |
| Error message | Describes the failure |
| Service context | Identifies the affected application or service |
| Error Reporting dashboard | Displays grouped errors and their occurrence information |
| Notification | Alerts configured recipients about relevant error activity |

# 🗁 Error Events

An error event represents one occurrence of an application error.

Example:

```text
2026-11-30 10:30:00
TypeError: Cannot read properties of undefined
at getUser (/app/services/user.js:25:18)
```

If the same error occurs repeatedly, Error Reporting can group matching events into a single error group.

An error group helps developers analyze repeated failures without treating every occurrence as an unrelated issue.

# 🗁 Error Groups

An error group represents a collection of similar errors.

For example, an application might generate the same exception thousands of times:

```text
TypeError: Cannot read properties of undefined
```

Error Reporting identifies similar occurrences and organizes them into a group.

An error group can provide information such as:

* Error message.
* Exception type.
* Stack trace.
* First and most recent occurrence.
* Number of occurrences.
* Affected service or application.
* Available error context.

Grouping makes recurring problems easier to prioritize and investigate.

# 🗁 Error Grouping

Error Reporting uses error information, including exception messages and stack traces, to determine whether events belong to the same group.

Conceptual example:

```mermaid
flowchart TD
    A["Application Errors"] --> B["Error Event 1"]
    A --> C["Error Event 2"]
    A --> D["Error Event 3"]
    A --> E["Error Event 4"]
    B --> F["Error Group A"]
    C --> F
    D --> G["Error Group B"]
    E --> F
```

Events with sufficiently similar characteristics may be grouped together.

Not every error with the same severity or HTTP status belongs to the same group. The actual grouping depends on the error details and stack trace information.

# 🗁 Stack Traces

A stack trace shows the sequence of function calls associated with an exception.

Example:

```text
TypeError: Cannot read properties of undefined

    at getUser (/app/services/user.js:25:18)
    at findUser (/app/repositories/user.js:42:12)
    at processRequest (/app/controllers/user.js:61:10)
    at Layer.handleRequest (/app/node_modules/router/lib/layer.js:152:17)
```

A stack trace helps developers identify:

* The function where the exception occurred.
* The source file.
* The line number.
* The calling functions.
* The execution path leading to the failure.

Stack traces are especially useful when investigating production errors that cannot be reproduced easily.

# 🗁 Error Reporting Dashboard

The Error Reporting interface provides a centralized view of application errors.

Open:

[Google Cloud Error Reporting](https://console.cloud.google.com/errors)

The dashboard helps developers:

* Review error groups.
* Inspect individual errors.
* View stack traces.
* Identify recurring failures.
* Examine error trends.
* Filter errors by service or time range.
* Navigate to related logs.

Available information depends on the error source and the metadata supplied by the application.

# 🗁 Error Reporting and Cloud Logging

Cloud Logging and Error Reporting serve different purposes.

| Feature | Cloud Logging | Error Reporting |
|---|---|---|
| Primary purpose | Collect and analyze log entries | Identify and group application errors |
| Main data | Logs and events | Supported application error events |
| Search | Logging Query Language | Error group filters and dashboard controls |
| Stack traces | Can store stack trace information | Uses supported exception information for error analysis |
| Metrics | Supports log-based metrics | Provides error occurrence information |
| Investigation | Detailed event and infrastructure analysis | Focused exception investigation |
| Integration | Receives application and infrastructure logs | Analyzes supported error information from integrated sources |

Cloud Logging is the general-purpose logging service.

Error Reporting is focused on identifying and organizing application errors.

The two services complement each other.

# 🗁 Supported Error Sources

Error Reporting can work with supported application environments and error-reporting integrations.

Examples include:

| Source | Error Information |
|---|---|
| App Engine | Application exceptions |
| Cloud Run | Supported application errors in service logs |
| Compute Engine | Application errors collected through logging integrations |
| Google Kubernetes Engine | Supported container application errors |
| External applications | Errors reported through supported integrations or APIs |

The availability of automatic error detection depends on the runtime, log format, and integration.

# 🗁 Error Log Requirements

For automatic error detection, applications should produce useful exception information.

A basic error log might look like:

```text
ERROR: Database connection failed
```

However, this message alone may not provide enough information for meaningful exception grouping.

A more useful error record includes:

```json
{
  "severity": "ERROR",
  "message": "Database connection failed",
  "service": "backend-api",
  "exception": {
    "type": "DatabaseConnectionError",
    "message": "Connection timeout",
    "stack": "DatabaseConnectionError: Connection timeout\n    at connect (/app/db.js:20:10)"
  }
}
```

For automatic Error Reporting integration, use the supported error-reporting log structure and fields. A generic JSON field named `exception` does not by itself guarantee recognition.

The supported structured logging format includes the `@type` field for the Error Reporting API's reported error-event structure when using that integration.

# 🗁 Reporting Errors Through Cloud Logging

One supported approach is to write an error log containing the Error Reporting API structure.

Example:

```javascript
const error = new Error("Database connection failed");

const entry = {
  severity: "ERROR",
  serviceContext: {
    service: "backend-api",
    version: "1.0.0"
  },
  message: error.stack
};

console.error(JSON.stringify({
  "@type": "type.googleapis.com/google.devtools.clouderrorreporting.v1beta1.ReportedErrorEvent",
  ...entry
}));
```

The service context identifies the application and its version.

For production applications, use a supported logging library or integration to produce the expected structure consistently.

# 🗁 Service Context

Service context identifies the application or service associated with an error.

It commonly includes:

* Service name.
* Service version.

Example:

```json
{
  "serviceContext": {
    "service": "payment-api",
    "version": "2.4.0"
  }
}
```

Service context helps distinguish errors across application components and releases.

For example:

```text
Service: payment-api
Version: 2.4.0
```

This information is useful when investigating whether a particular deployment introduced a new failure.

# 🗁 Error Reporting for Node.js

A Node.js application should capture exceptions and provide useful error information.

Example:

```javascript
function getUser(userId) {
  if (!userId) {
    throw new Error("User ID is required");
  }

  return {
    id: userId,
    name: "Example User"
  };
}

try {
  getUser(null);
} catch (error) {
  console.error(error.stack);
}
```

For a production application, use a supported Error Reporting integration or construct the supported reported-error structure.

A basic `console.error()` statement is useful for diagnostics, but it does not guarantee that every error will automatically appear in Error Reporting.

# 🗁 Error Reporting for Python

Python applications should capture exceptions with their traceback information.

Example:

```python
import logging

logger = logging.getLogger("backend-api")
logger.setLevel(logging.ERROR)

try:
    result = 10 / 0
except Exception:
    logger.exception("Application operation failed")
```

The `logger.exception()` method includes exception traceback information when called inside an exception handler.

For automatic Error Reporting integration, ensure the logging output follows the supported error-reporting format or use an appropriate integration.

# 🗁 Error Reporting for Java

Java applications should preserve exception information when logging failures.

Example:

```java
import java.util.logging.Level;
import java.util.logging.Logger;

public class PaymentService {

    private static final Logger logger =
        Logger.getLogger(PaymentService.class.getName());

    public void processPayment() {
        try {
            throw new RuntimeException(
                "Payment processing failed"
            );
        } catch (Exception exception) {
            logger.log(
                Level.SEVERE,
                "Payment processing failed",
                exception
            );
        }
    }
}
```

A supported logging integration should forward the exception information in a format that Error Reporting can recognize.

# 🗁 Reporting Errors Through the Error Reporting API

Applications can report errors directly using the Error Reporting API.

The API provides the `report` method for submitting reported error events.

API endpoint:

```text
POST https://clouderrorreporting.googleapis.com/v1beta1/projects/PROJECT_ID/events:report
```

Example request body:

```json
{
  "eventTime": "2026-11-30T10:30:00Z",
  "serviceContext": {
    "service": "backend-api",
    "version": "1.0.0"
  },
  "message": "DatabaseConnectionError: Connection timeout\n    at connect (/app/db.js:20:10)"
}
```

The request should be authenticated using an appropriate Google Cloud identity.

The API requires the appropriate Error Reporting permissions.

The application should not expose credentials or API access tokens in source code or logs.

# 🗁 Error Reporting IAM Permissions

IAM controls who can view and manage Error Reporting information.

Commonly relevant roles include:

| Role | Purpose |
|---|---|
| `roles/errorreporting.viewer` | View error groups and events |
| `roles/errorreporting.user` | Access supported Error Reporting functionality |
| `roles/errorreporting.admin` | Administer Error Reporting resources and configuration |

For applications that report errors through the API, grant the identity the appropriate permission required for error reporting.

Use least-privilege access rather than assigning broad project-level permissions unnecessarily.

# 🗁 Error Notifications

Error Reporting can notify configured recipients about relevant error activity.

Notifications help development and operations teams discover failures without continuously checking the dashboard.

Typical notification scenarios include:

* A new error group appears.
* An application starts producing a previously unseen exception.
* A recurring application error needs investigation.

Notification availability and behavior depend on the service configuration and supported notification integrations.

For operational alerting, Cloud Monitoring alerting policies can also be configured around suitable metrics and conditions.

# 🗁 Error Reporting and Cloud Monitoring

Cloud Monitoring provides metrics, dashboards, and alerting capabilities.

Error Reporting focuses on application error identification and grouping.

Together, they provide a broader observability workflow.

```mermaid
flowchart TD
    A["Application"] --> B["Cloud Logging"]
    B --> C["Error Reporting"]
    B --> D["Log-Based Metrics"]
    C --> E["Error Groups"]
    D --> F["Cloud Monitoring"]
    F --> G["Dashboards"]
    F --> H["Alerting Policies"]
    E --> I["Developer Investigation"]
    H --> I
    I --> J["Application Fix"]
    J --> K["New Deployment"]
```

Example:

1. An application begins generating database exceptions.
2. Cloud Logging receives the error records.
3. Error Reporting groups similar exceptions.
4. A log-based metric tracks the number of matching failures.
5. Cloud Monitoring evaluates the metric.
6. An alert notifies the responsible team.
7. Developers inspect the error group and related logs.
8. The application is corrected and redeployed.

# 🗁 Error Investigation Workflow

A structured investigation process makes error resolution more efficient.

**Step 1: Identify the error group**

Open the Error Reporting dashboard and locate the affected group.

**Step 2: Inspect the error message**

Understand the exception type and message.

**Step 3: Examine the stack trace**

Identify the function, file, and line associated with the exception.

**Step 4: Determine the affected service**

Review the service context and version.

**Step 5: Inspect related logs**

Open Cloud Logging and search for related events.

**Step 6: Identify the root cause**

Investigate application code, configuration, dependencies, and infrastructure.

**Step 7: Apply the correction**

Fix the underlying problem and test the change.

**Step 8: Deploy the correction**

Release the updated application.

**Step 9: Verify the result**

Check whether the error continues to occur.

# 🗁 Troubleshooting Error Reporting

| Problem | Possible Cause | Solution |
|---|---|---|
| Error does not appear | Error format is unsupported | Use a supported integration or reported-error structure |
| Stack trace is missing | Application logs only the message | Preserve and report the exception stack |
| Errors are grouped incorrectly | Insufficient or inconsistent error context | Standardize exception messages and stack information |
| Error Reporting shows no events | Wrong project or time range | Verify the selected project and time range |
| API request is rejected | Missing IAM permissions | Grant the required reporting permissions |
| API request fails | Invalid request body | Validate the API payload |
| New deployment errors are difficult to identify | Missing service version | Include service context |
| Error notifications are not received | Notification configuration issue | Review supported notification settings |
| Cloud Run errors are missing | Application output or integration issue | Inspect service logs and error format |
| Error count differs from log count | Not every error log is a recognized error event | Compare supported error events with general log entries |

# 🗁 Error Monitoring Best Practices

* Use structured application logging.
* Preserve exception messages and stack traces.
* Include service names and release versions.
* Use consistent error-reporting formats.
* Avoid swallowing exceptions silently.
* Avoid logging sensitive information.
* Separate expected business outcomes from unexpected application failures.
* Group related errors through consistent exception handling.
* Correlate errors with request and trace identifiers.
* Review new error groups after deployments.
* Use Cloud Monitoring for metric-based alerting.
* Investigate recurring errors based on impact and frequency.
* Test error reporting before production deployment.
* Apply least-privilege IAM permissions.
* Maintain a documented incident investigation process.

# 🗁 Practical Lab: Generate and Investigate Application Errors

**Requirements**

* Google Cloud project.
* Google Cloud CLI.
* Cloud Logging API enabled.
* A Cloud Run application.
* Appropriate logging and Error Reporting permissions.

**Step 1: Configure the project**

```bash
gcloud config set project PROJECT_ID
```

**Step 2: Enable required APIs**

```bash
gcloud services enable \
  logging.googleapis.com \
  clouderrorreporting.googleapis.com
```

**Step 3: Create a Node.js application**

Create `app.js`:

```javascript
const http = require("http");

const server = http.createServer((req, res) => {
  if (req.url === "/error") {
    try {
      throw new Error("Intentional application test failure");
    } catch (error) {
      console.error(JSON.stringify({
        severity: "ERROR",
        message: error.stack,
        service: "error-reporting-lab",
        version: "1.0.0"
      }));

      res.writeHead(500, {
        "Content-Type": "application/json"
      });

      res.end(JSON.stringify({
        error: "Internal server error"
      }));

      return;
    }
  }

  res.writeHead(200, {
    "Content-Type": "application/json"
  });

  res.end(JSON.stringify({
    status: "Application is running"
  }));
});

const port = process.env.PORT || 8080;

server.listen(port, () => {
  console.log(JSON.stringify({
    severity: "INFO",
    message: "Application started",
    service: "error-reporting-lab",
    version: "1.0.0"
  }));
});
```

**Step 4: Create the package configuration**

Create `package.json`:

```json
{
  "name": "error-reporting-lab",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "node app.js"
  }
}
```

**Step 5: Create a Dockerfile**

```dockerfile
FROM node:22-slim

WORKDIR /app

COPY package.json ./
COPY app.js ./

ENV PORT=8080

EXPOSE 8080

CMD ["npm", "start"]
```

**Step 6: Deploy to Cloud Run**

```bash
gcloud run deploy error-reporting-lab \
  --source . \
  --region REGION \
  --allow-unauthenticated
```

Use an appropriate region for the project.

**Step 7: Retrieve the service URL**

```bash
gcloud run services describe error-reporting-lab \
  --region REGION \
  --format="value(status.url)"
```

**Step 8: Generate an application error**

Open the service URL with the `/error` path.

Example:

```text
https://SERVICE_URL/error
```

The application intentionally generates an exception and writes its stack trace to standard error.

**Step 9: Inspect Cloud Logging**

Open:

<https://console.cloud.google.com/logs>

Use the following query:

```text
resource.type = "cloud_run_revision"
resource.labels.service_name = "error-reporting-lab"
severity >= ERROR
```

**Step 10: Inspect Error Reporting**

Open:

<https://console.cloud.google.com/errors>

Check whether the reported exception appears as an error group.

The basic JSON example above is useful for log inspection, but automatic error grouping is dependent on supported Error Reporting event formatting or integration. If the event does not appear, use the supported reported-error structure or the Error Reporting API.

**Step 11: Generate repeated failures**

Request the `/error` endpoint multiple times.

Observe how matching recognized error events are grouped.

**Step 12: Investigate the stack trace**

Identify:

* The exception message.
* The application source location.
* The affected service.
* The service version.
* The related Cloud Logging entries.

**Step 13: Clean up**

Delete the test service when it is no longer needed:

```bash
gcloud run services delete error-reporting-lab \
  --region REGION
```

# 🗁 Knowledge Check

1. What is Google Cloud Error Reporting?
2. What is the difference between an error event and an error group?
3. Why are stack traces important?
4. How does Error Reporting integrate with Cloud Logging?
5. What information is included in a service context?
6. Why should applications include a service version?
7. How does Error Reporting group similar exceptions?
8. Does every `ERROR` severity log automatically become an Error Reporting event?
9. How can applications report errors directly?
10. What is the purpose of the Error Reporting API?
11. How can developers investigate an error group?
12. What is the difference between Error Reporting and Cloud Monitoring?
13. How can log-based metrics complement Error Reporting?
14. Why should applications preserve exception information?
15. How can developers investigate errors introduced by a deployment?
16. What causes missing stack traces?
17. How can inconsistent exception messages affect error grouping?
18. What IAM permissions are needed for error reporting?
19. How can error notifications improve incident response?
20. What information should be included in production error logs?

# 🗁 Official Documentation

* [Error Reporting Overview](https://cloud.google.com/error-reporting/docs)
* [Error Reporting Console](https://console.cloud.google.com/errors)
* [Error Reporting API](https://cloud.google.com/error-reporting/reference/rest)
* [Report Errors](https://cloud.google.com/error-reporting/docs/formatting-error-messages)
* [Error Reporting API Reference](https://cloud.google.com/error-reporting/reference/rest/v1beta1/projects.events/report)
* [Cloud Logging](https://cloud.google.com/logging/docs)
* [Structured Logging](https://cloud.google.com/logging/docs/structured-logging)
* [Cloud Monitoring](https://cloud.google.com/monitoring/docs)
