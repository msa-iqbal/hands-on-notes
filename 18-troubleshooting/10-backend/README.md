# Backend Troubleshooting

Backend troubleshooting is the systematic process of identifying, diagnosing, and resolving problems affecting server-side applications, services, APIs, background workers, and their supporting infrastructure.

A backend application typically handles:

* HTTP requests and API endpoints.
* Business logic and application workflows.
* Database communication.
* Authentication and authorization.
* File uploads and downloads.
* Background jobs and scheduled tasks.
* External service integrations.
* Caching and session management.
* Logging, monitoring, and error handling.
* Resource management and application performance.

Backend failures can affect the entire application or only specific features. For example, a database connection failure may prevent users from retrieving information, while an authentication failure may affect only protected endpoints.

Effective troubleshooting requires identifying the failing component, collecting relevant evidence, isolating the root cause, applying a controlled correction, and verifying that the application has recovered.

# 🗁 Backend Troubleshooting Scope

This section covers common backend application problems across different languages, frameworks, databases, and deployment environments.

The troubleshooting topics include:

| File | Topic | Main focus |
|---|---|---|
| `01-application-not-starting.md` | Application Not Starting | Startup failures, configuration, ports, and service initialization |
| `02-dependency-installation-failure.md` | Dependency Installation Failure | Package managers, missing packages, version conflicts, and lockfiles |
| `03-module-not-found.md` | Module Not Found | Import paths, package resolution, and module configuration |
| `04-runtime-error.md` | Runtime Error | Exceptions, application crashes, and unexpected execution failures |
| `05-api-error.md` | API Error | HTTP errors, request handling, response validation, and API debugging |
| `06-database-connection-failure.md` | Database Connection Failure | Connectivity, credentials, network access, and database configuration |
| `07-authentication-problem.md` | Authentication Problem | Login failures, token validation, sessions, and identity verification |
| `08-authorization-failure.md` | Authorization Failure | Permissions, roles, policies, and access-control decisions |
| `09-file-upload-failure.md` | File Upload Failure | Multipart requests, storage, file validation, and upload limits |
| `10-memory-leak.md` | Memory Leak | Unreleased resources, growing memory usage, and heap analysis |
| `11-high-cpu-usage.md` | High CPU Usage | CPU-intensive operations, inefficient code, and performance analysis |

# 🗁 Common Backend Failure Categories

Backend problems can be grouped into several categories.

**1. Application startup problems**

The application cannot initialize or begin accepting requests.

Typical causes:

* Missing environment variables.
* Invalid configuration.
* Incorrect startup command.
* Port conflicts.
* Missing dependencies.
* Database initialization failures.
* Insufficient permissions.
* Runtime version incompatibility.

**2. Dependency and module problems**

The application cannot locate or load required packages.

Typical causes:

* Missing packages.
* Incorrect import paths.
* Dependency version conflicts.
* Invalid module configuration.
* Incorrect package installation.
* Case-sensitive filesystem differences.

**3. Runtime and application logic problems**

The application starts successfully but encounters errors while processing requests or executing background tasks.

Typical causes:

* Unhandled exceptions.
* Invalid input.
* Null or undefined values.
* Incorrect data handling.
* Unexpected external service responses.
* Resource exhaustion.
* Concurrency problems.

**4. API and communication problems**

Clients cannot communicate with backend endpoints correctly.

Typical causes:

* Incorrect HTTP methods.
* Invalid request payloads.
* Incorrect response formats.
* Routing errors.
* CORS configuration.
* Authentication failures.
* Reverse proxy problems.
* Network timeouts.

**5. Database problems**

The application cannot communicate with its database or execute queries successfully.

Typical causes:

* Incorrect credentials.
* Database service unavailable.
* Network connectivity failures.
* Connection pool exhaustion.
* Database permission problems.
* Schema mismatches.
* Query timeouts.

**6. Security and access-control problems**

Users or services cannot authenticate or access authorized resources.

Typical causes:

* Invalid credentials.
* Expired tokens.
* Incorrect session configuration.
* Missing permissions.
* Incorrect role assignments.
* Invalid authorization policies.
* Misconfigured identity providers.

**7. File handling problems**

The application cannot receive, validate, process, or store uploaded files.

Typical causes:

* Request size limits.
* Incorrect multipart configuration.
* Invalid file permissions.
* Insufficient storage.
* Unsupported file types.
* Storage service failures.
* Incorrect file paths.

**8. Performance and resource problems**

The backend becomes slow, unstable, or unavailable under workload.

Typical causes:

* Memory leaks.
* High CPU usage.
* Inefficient database queries.
* Excessive concurrency.
* Blocking operations.
* Unbounded queues.
* Large payload processing.
* Insufficient infrastructure resources.

# 🗁 Backend Request Processing Architecture

A typical backend request passes through several application and infrastructure components.

```mermaid
flowchart TD
    A["Client Application"] --> B["DNS Resolution"]
    B --> C["Network and Load Balancer"]
    C --> D["Reverse Proxy"]
    D --> E["Backend Application Server"]
    E --> F["Routing and Middleware"]
    F --> G["Authentication and Authorization"]
    G --> H["Business Logic"]
    H --> I["Database or Cache"]
    H --> J["External Services"]
    H --> K["File Storage"]
    I --> L["Response Processing"]
    J --> L
    K --> L
    L --> M["HTTP Response"]
    M --> A
```

A failure at any stage can affect the final response.

For example:

* DNS problems prevent the client from reaching the service.
* Reverse proxy problems may produce gateway errors.
* Application startup failures prevent request processing.
* Middleware errors may reject requests.
* Authentication failures may return `401 Unauthorized`.
* Authorization failures may return `403 Forbidden`.
* Database failures may prevent data retrieval.
* External service failures may interrupt application workflows.

Understanding this request lifecycle helps narrow down the failing component.

# 🗁 Establish a Backend Troubleshooting Workflow

Use a consistent troubleshooting process rather than changing multiple components at once.

```mermaid
flowchart TD
    A["Backend Problem Reported"] --> B["Identify Affected Endpoint or Service"]
    B --> C["Collect Logs and Error Details"]
    C --> D["Check Application Health"]
    D --> E["Check Runtime and Configuration"]
    E --> F["Check Dependencies and Modules"]
    F --> G["Check Database and External Services"]
    G --> H["Reproduce the Failure"]
    H --> I["Identify Root Cause"]
    I --> J["Apply Controlled Fix"]
    J --> K["Restart or Redeploy if Required"]
    K --> L["Run Functional and Integration Tests"]
    L --> M{"Problem Resolved?"}
    M -->|No| C
    M -->|Yes| N["Monitor and Document"]
```

**Step 1: Identify the affected service**

Determine:

* Which backend application is affected?
* Which endpoint or operation fails?
* Is the issue affecting all users or specific users?
* Did the problem start after a deployment?
* Is the failure continuous or intermittent?

**Step 2: Collect evidence**

Gather:

* Error messages.
* Application logs.
* HTTP status codes.
* Request and response details.
* Server resource usage.
* Database logs.
* Recent deployment information.
* Relevant configuration changes.

**Step 3: Check service health**

Verify whether the backend process is running and accepting requests.

**Step 4: Inspect dependencies**

Check database connectivity, cache availability, message brokers, and external services.

**Step 5: Reproduce the failure**

Use an API client, test request, or application workflow to reproduce the problem.

**Step 6: Identify the root cause**

Separate the original failure from secondary errors.

**Step 7: Apply and verify a correction**

Change only the necessary component and test the affected functionality.

**Step 8: Monitor the application**

Confirm that the service remains stable after the correction.

# 🗁 Essential Backend Diagnostic Commands

The following commands provide a starting point for diagnosing backend problems on Linux systems. Adapt them to the actual operating system and deployment environment.

**Check running processes**

```bash
ps aux
```

Search for a specific application:

```bash
ps aux | grep node
```

**Check listening ports**

```bash
sudo ss -tulpn
```

Check a specific port:

```bash
sudo ss -lntp | grep ':3000'
```

**Check service status**

```bash
sudo systemctl status my-backend.service
```

**Inspect service logs**

```bash
sudo journalctl -u my-backend.service -n 100
```

Follow logs continuously:

```bash
sudo journalctl -u my-backend.service -f
```

**Check memory usage**

```bash
free -h
```

**Check CPU and process usage**

```bash
top
```

Alternatively:

```bash
htop
```

**Check disk capacity**

```bash
df -h
```

**Check network connectivity**

```bash
ping -c 4 example.com
```

**Check an HTTP endpoint**

```bash
curl -i http://localhost:3000/health
```

**Inspect detailed HTTP communication**

```bash
curl -v http://localhost:3000/api/status
```

**Check DNS resolution**

```bash
getent hosts example.com
```

**Inspect active TCP connections**

```bash
sudo ss -antp
```

These commands help identify whether a failure is associated with the application process, operating system, network, or external dependencies.

# 🗁 Check Application Logs

Application logs are among the most useful sources of backend troubleshooting evidence.

Common log levels:

| Level | Purpose |
|---|---|
| `TRACE` | Very detailed execution information |
| `DEBUG` | Diagnostic information for development and investigation |
| `INFO` | Normal application events |
| `WARN` | Unexpected conditions that do not necessarily stop execution |
| `ERROR` | Operations that failed |
| `FATAL` | Critical failures that may prevent continued execution |

Example structured log:

```json
{
    "timestamp": "2026-12-06T09:30:00Z",
    "level": "ERROR",
    "service": "backend-api",
    "message": "Database connection failed",
    "requestId": "req-12345",
    "errorCode": "DB_CONNECTION_ERROR"
}
```

Useful logging practices:

* Include timestamps.
* Identify the service and environment.
* Include request or correlation identifiers.
* Record relevant error details.
* Capture stack traces where appropriate.
* Avoid logging passwords, access tokens, or sensitive personal information.
* Use consistent log formats.
* Centralize logs for distributed applications.

A correlation ID helps trace a request across multiple services.

# 🗁 Understand HTTP Status Codes

HTTP status codes provide useful clues when troubleshooting backend APIs.

| Status code | Meaning | Common backend issue |
|---|---|---|
| `200` | OK | Request completed successfully |
| `201` | Created | Resource successfully created |
| `204` | No Content | Request succeeded without a response body |
| `400` | Bad Request | Invalid request data |
| `401` | Unauthorized | Missing or invalid authentication |
| `403` | Forbidden | Insufficient permissions |
| `404` | Not Found | Missing route or resource |
| `405` | Method Not Allowed | Unsupported HTTP method |
| `408` | Request Timeout | Request processing timed out |
| `409` | Conflict | Resource or state conflict |
| `413` | Content Too Large | Request body exceeds configured limits |
| `415` | Unsupported Media Type | Incorrect request content type |
| `422` | Unprocessable Content | Request validation failure |
| `429` | Too Many Requests | Rate limit exceeded |
| `500` | Internal Server Error | Unexpected backend failure |
| `502` | Bad Gateway | Invalid response from an upstream service |
| `503` | Service Unavailable | Service temporarily unavailable |
| `504` | Gateway Timeout | Upstream service did not respond in time |

A status code does not always identify the root cause. Correlate it with application logs, request details, and infrastructure information.

# 🗁 Inspect Environment Configuration

Backend applications often depend on environment variables for runtime configuration.

Example:

```env
APP_ENV=production
APP_PORT=3000

DATABASE_HOST=127.0.0.1
DATABASE_PORT=5432
DATABASE_NAME=application_db
DATABASE_USER=app_user

REDIS_HOST=127.0.0.1
REDIS_PORT=6379
```

Check:

* Required variables are defined.
* Variable names are correct.
* Values match the target environment.
* Ports and hostnames are correct.
* Configuration files are loaded.
* Secrets are provided securely.
* Development settings are not accidentally used in production.

Avoid exposing sensitive environment values in terminal output, application logs, or public diagnostic reports.

# 🗁 Check Database and External Dependencies

A backend service often relies on multiple systems.

Typical dependencies include:

* PostgreSQL.
* MySQL.
* MongoDB.
* Redis.
* RabbitMQ.
* Kafka.
* Object storage.
* Payment gateways.
* Email services.
* Third-party REST APIs.
* Identity providers.

Check each dependency independently.

For example, verify a database endpoint:

```bash
nc -vz database.example.com 5432
```

Verify an external HTTP service:

```bash
curl -I https://api.example.com/health
```

A reachable port does not prove that authentication, application protocol negotiation, or database queries are working. Continue with service-specific health checks.

# 🗁 Check Application Health and Readiness

A backend should expose health information that helps operators determine whether it is functioning correctly.

Two useful health-check concepts are:

| Check | Purpose |
|---|---|
| Liveness | Determines whether the application process is alive |
| Readiness | Determines whether the application can accept traffic |

Example endpoints:

```text
GET /health/live
GET /health/ready
```

A liveness check should generally avoid failing merely because an external dependency is temporarily unavailable.

A readiness check may include critical dependency checks, such as database connectivity, when the application cannot safely serve requests without them.

Example response:

```json
{
    "status": "healthy",
    "service": "backend-api",
    "checks": {
        "database": "healthy",
        "cache": "healthy"
    }
}
```

Health-check endpoints should not expose credentials, internal secrets, or unnecessary infrastructure details.

# 🗁 Backend Troubleshooting Best Practices

* Reproduce the issue before changing application configuration.
* Identify the affected service and endpoint.
* Inspect the earliest relevant error in the logs.
* Use request IDs to trace distributed requests.
* Verify runtime and dependency compatibility.
* Check environment-specific configuration.
* Test database and external service connectivity independently.
* Monitor CPU, memory, disk, and network usage.
* Avoid exposing secrets in diagnostic output.
* Apply changes incrementally.
* Preserve logs and relevant deployment information.
* Test the actual production configuration.
* Verify recovery from the client's perspective.
* Document root causes and corrective actions.

# 🗁 Troubleshooting Documentation Structure

The Backend troubleshooting section is organized into individual documents, each addressing one specific failure category.

Follow the files in their defined order:

1. Application Not Starting
2. Dependency Installation Failure
3. Module Not Found
4. Runtime Error
5. API Error
6. Database Connection Failure
7. Authentication Problem
8. Authorization Failure
9. File Upload Failure
10. Memory Leak
11. High CPU Usage

Each document provides focused diagnostic procedures, common causes, practical commands, corrective actions, and verification steps.

# 🗁 Summary

Backend troubleshooting requires understanding how application code, runtime environments, APIs, databases, external services, and infrastructure work together.

Start by identifying the affected component and collecting evidence from logs, health checks, HTTP responses, and system diagnostics.

Investigate the failure systematically, isolate its root cause, apply a controlled correction, and verify the application from both operational and functional perspectives.

The following documents cover the individual backend failure categories in detail.
