# Serverless Function Issues

Serverless functions execute application code in a managed runtime without requiring developers to provision or maintain the underlying servers. Platforms such as AWS Lambda, Azure Functions, and Google Cloud Functions manage infrastructure, runtime execution, and scaling.

Despite this abstraction, serverless applications can experience failures involving invocation, deployment, runtime initialization, permissions, event sources, networking, resource limits, and integrations.

This document provides a systematic approach to identifying, diagnosing, and resolving serverless function problems.

# 🗁 Serverless Function Failure Categories

### 🖆 Common Failure Types

| Failure category | Typical symptoms | Possible causes |
|---|---|---|
| Invocation failure | Function never executes | Incorrect endpoint, trigger, or event source |
| Deployment failure | New version cannot be published | Invalid package, configuration, or permissions |
| Runtime failure | Function crashes during execution | Runtime incompatibility or application exception |
| Handler failure | Function cannot locate entry point | Incorrect handler configuration |
| Permission failure | Access denied errors | Missing execution permissions |
| Timeout | Execution exceeds configured duration | Slow dependencies or insufficient optimization |
| Throttling | Requests are rejected | Concurrency limits or service quotas |
| Memory exhaustion | Function terminates unexpectedly | Insufficient memory allocation |
| Networking failure | External services are unreachable | Incorrect VPC, firewall, DNS, or routing |
| Dependency failure | Import or module errors | Missing packages or incompatible dependencies |
| Event processing failure | Events are lost, delayed, or duplicated | Retry configuration or event source problems |

### 🖆 Serverless Troubleshooting Workflow

A consistent troubleshooting workflow prevents random configuration changes and helps isolate the failing component.

```mermaid
flowchart TD
    A["Serverless Function Failure"] --> B["Identify Trigger and Invocation"]
    B --> C["Inspect Function Logs"]
    C --> D["Check Deployment and Runtime"]
    D --> E["Verify Permissions"]
    E --> F["Inspect Configuration and Dependencies"]
    F --> G["Check Networking and Integrations"]
    G --> H["Review Timeout and Resource Limits"]
    H --> I["Apply Corrective Action"]
    I --> J["Test Function"]
    J --> K{"Resolved?"}
    K -->|Yes| L["Document Root Cause"]
    K -->|No| C
```

# 🗁 Invocation Problems

### 🖆 Understanding Invocation Failures

An invocation occurs when a function receives a request or event and begins execution.

Functions can be invoked through:

* HTTP endpoints.
* API gateways.
* Message queues.
* Event buses.
* Object storage events.
* Scheduled events.
* Database change streams.
* Direct SDK or CLI calls.

A function that is deployed successfully may still fail to execute because its trigger is missing, disabled, incorrectly configured, or unable to reach the function.

### 🖆 Common Invocation Problems

| Problem | Possible cause | Troubleshooting |
|---|---|---|
| Function is never invoked | Trigger is not configured | Inspect event source configuration |
| HTTP request returns 404 | Incorrect endpoint or route | Verify API configuration |
| HTTP request returns 403 | Authentication or authorization failure | Inspect API and function permissions |
| HTTP request returns 500 | Application or integration failure | Inspect execution logs |
| Scheduled execution does not occur | Incorrect schedule or timezone | Inspect scheduler configuration |
| Queue messages remain pending | Event source mapping failure | Inspect queue and consumer configuration |
| Duplicate execution | At-least-once delivery or retries | Implement idempotency |

### 🖆 Verify Function Invocation

For AWS Lambda:

```bash
aws lambda invoke \
  --function-name my-function \
  --payload '{"message":"hello"}' \
  --cli-binary-format raw-in-base64-out \
  response.json
```

Inspect the response:

```bash
cat response.json
```

For Azure Functions, inspect the function's invocation and execution logs through the Azure portal or Application Insights.

For Google Cloud Functions:

```bash
gcloud functions describe FUNCTION_NAME \
  --gen2 \
  --region=REGION
```

For an HTTP-triggered function, verify that the configured endpoint is correct and that the caller has the required authorization.

### 🖆 Diagnose Trigger Configuration

Verify:

* The event source exists.
* The trigger is enabled.
* The trigger references the correct function.
* The function has permission to receive events.
* The event payload matches the expected schema.
* The event source can reach the function.
* The trigger's retry and failure behavior is configured correctly.

# 🗁 Deployment and Packaging Problems

### 🖆 Common Deployment Failures

Deployment failures occur when a platform cannot accept, validate, or activate a function package.

Typical causes include:

* Invalid deployment archive.
* Incorrect directory structure.
* Missing entry point.
* Unsupported runtime version.
* Missing dependencies.
* Package size limits.
* Invalid environment configuration.
* Insufficient deployment permissions.
* Incorrect artifact or container image reference.

### 🖆 Inspect Deployment Configuration

For AWS Lambda:

```bash
aws lambda get-function \
  --function-name my-function
```

Inspect the runtime and handler:

```bash
aws lambda get-function-configuration \
  --function-name my-function
```

For Azure Functions:

```bash
az functionapp config appsettings list \
  --name my-function-app \
  --resource-group my-resource-group
```

For Google Cloud Functions:

```bash
gcloud functions describe FUNCTION_NAME \
  --gen2 \
  --region=REGION \
  --format=yaml
```

### 🖆 Validate Package Structure

A Python Lambda deployment package might contain:

```text
deployment-package/
├── lambda_function.py
├── requests/
├── urllib3/
└── certifi/
```

The handler configured as `lambda_function.handler` expects a Python file named `lambda_function.py` containing a callable named `handler`.

Example:

```python
def handler(event, context):
    return {
        "statusCode": 200,
        "body": "Function executed successfully"
    }
```

A common mistake is packaging the project directory itself instead of its contents, causing the platform to be unable to locate the handler or dependencies.

### 🖆 Deployment Troubleshooting Checklist

* Confirm the selected runtime is supported.
* Verify the handler or entry-point name.
* Check the package directory structure.
* Confirm dependencies are included.
* Validate architecture compatibility.
* Check artifact size restrictions.
* Verify deployment credentials and permissions.
* Review build and deployment logs.
* Confirm the deployed version or revision is active.

# 🗁 Runtime and Handler Problems

### 🖆 Runtime Initialization Failures

A runtime initialization failure occurs when the execution environment cannot prepare the function for invocation.

Common causes:

* Unsupported runtime.
* Invalid runtime configuration.
* Missing shared libraries.
* Incompatible compiled dependencies.
* Invalid environment variables.
* Incorrect entry-point configuration.
* Startup code exceptions.

### 🖆 Handler Configuration

The handler identifies the function entry point that the platform executes.

Examples:

| Platform | Example handler configuration |
|---|---|
| AWS Lambda Python | `lambda_function.handler` |
| AWS Lambda Node.js | `index.handler` |
| Azure Functions Python | Function entry point configured by the project model |
| Google Cloud Functions Python | Configured function entry-point name |

A handler mismatch can prevent execution even when the package is deployed successfully.

### 🖆 Diagnose Runtime Errors

Inspect logs for messages such as:

```text
Runtime.ImportModuleError
Runtime.HandlerNotFound
ModuleNotFoundError
Cannot find module
SyntaxError
TypeError
```

Example Python diagnostic:

```python
import platform
import sys

def handler(event, context):
    return {
        "python_version": sys.version,
        "platform": platform.platform()
    }
```

Example Node.js diagnostic:

```javascript
exports.handler = async (event) => {
    return {
        nodeVersion: process.version,
        message: "Runtime initialized successfully"
    };
};
```

### 🖆 Runtime Compatibility

Compiled dependencies may be incompatible with the execution environment.

For example, a Python package containing native extensions may depend on:

* Operating system libraries.
* CPU architecture.
* Python ABI version.
* System-level shared libraries.

Build dependencies in an environment compatible with the target runtime and architecture.

# 🗁 Permission and Execution Role Problems

### 🖆 Understanding Execution Permissions

A serverless function usually executes using an identity assigned by its cloud platform.

That identity determines which resources the function can access.

Examples include:

* Reading objects from storage.
* Writing database records.
* Publishing messages.
* Retrieving secrets.
* Writing execution logs.
* Calling other cloud services.

A function may start successfully but fail when it attempts an unauthorized operation.

### 🖆 Common Permission Errors

| Error | Possible cause |
|---|---|
| AccessDenied | Missing resource permission |
| UnauthorizedOperation | Identity lacks required action |
| PermissionDenied | IAM policy or resource policy blocks access |
| 403 Forbidden | API or resource authorization failure |
| AuthenticationFailed | Invalid credentials or identity configuration |

### 🖆 AWS Lambda Execution Role

Inspect the function's execution role:

```bash
aws lambda get-function-configuration \
  --function-name my-function \
  --query 'Role'
```

Inspect attached policies:

```bash
aws iam list-attached-role-policies \
  --role-name my-lambda-role
```

Inspect inline policies:

```bash
aws iam list-role-policies \
  --role-name my-lambda-role
```

### 🖆 Azure Function Identity

Inspect the function application's identity:

```bash
az functionapp identity show \
  --name my-function-app \
  --resource-group my-resource-group
```

Verify:

* Managed identity is enabled when required.
* The identity has the necessary role assignment.
* The role is assigned at the correct resource scope.
* The target service supports the selected authentication method.

### 🖆 Google Cloud Function Identity

Inspect the function configuration:

```bash
gcloud functions describe FUNCTION_NAME \
  --gen2 \
  --region=REGION \
  --format="value(serviceConfig.serviceAccountEmail)"
```

Verify that the execution service account has the required IAM roles.

### 🖆 Permission Troubleshooting Strategy

1. Identify the function's execution identity.
2. Identify the resource being accessed.
3. Determine the exact denied operation.
4. Inspect identity policies.
5. Inspect resource-based policies.
6. Check organization-level restrictions.
7. Verify service-specific permissions.
8. Apply the minimum required permission.
9. Retry the operation and inspect logs.

# 🗁 Event Source and Payload Problems

### 🖆 Event Source Failures

Event-driven functions depend on external systems to deliver events.

Examples:

* AWS SQS and SNS.
* Amazon EventBridge.
* Amazon S3 notifications.
* Azure Event Grid.
* Azure Service Bus.
* Google Cloud Pub/Sub.
* Cloud Storage notifications.

Failures may occur before the function receives the event.

### 🖆 Event Delivery Problems

| Symptom | Possible cause |
|---|---|
| Events are not delivered | Trigger configuration or permissions |
| Events are delayed | Backlog or throttling |
| Messages are repeatedly processed | Function failure or retry behavior |
| Events are discarded | Retention or delivery policy |
| Function rejects events | Invalid payload schema |
| Duplicate business operations | Non-idempotent processing |

### 🖆 Validate Event Payloads

Example event:

```json
{
  "eventType": "order.created",
  "eventId": "evt-1001",
  "timestamp": "2026-12-01T10:00:00Z",
  "data": {
    "orderId": "ORD-1001",
    "amount": 2500
  }
}
```

A function expecting `data.orderId` may fail if the event source sends a different structure.

Validate incoming payloads before processing:

```python
def handler(event, context):
    data = event.get("data", {})

    order_id = data.get("orderId")

    if not order_id:
        raise ValueError("Missing orderId")

    return {
        "orderId": order_id,
        "status": "accepted"
    }
```

### 🖆 Handle Duplicate Events

Some event systems provide at-least-once delivery. This means an event can be delivered more than once.

Use idempotency to prevent duplicate side effects.

```python
def process_event(event, database):
    event_id = event["eventId"]

    if database.event_exists(event_id):
        return {
            "status": "already_processed"
        }

    database.record_event(event_id)

    perform_business_operation(event["data"])

    return {
        "status": "processed"
    }
```

For production systems, recording the idempotency key and committing business changes should be atomic where possible. Otherwise, a failure between those operations can still produce inconsistent processing.

### 🖆 Retry and Dead-Letter Handling

Configure retries and dead-letter destinations according to the event source's delivery semantics.

Important considerations:

* Maximum retry attempts.
* Maximum event age.
* Visibility timeout for queue messages.
* Message retention.
* Dead-letter queue configuration.
* Failure destination configuration.
* Poison-message handling.
* Replay procedures.

A dead-letter queue should be monitored and have an operational process for investigating and replaying failed events.

# 🗁 Timeout and Execution Duration Problems

### 🖆 Understanding Function Timeouts

A timeout occurs when function execution exceeds its configured maximum duration.

Common causes:

* Slow database queries.
* External API latency.
* Network connection delays.
* Large payload processing.
* Inefficient algorithms.
* Unbounded loops.
* Synchronous calls to multiple services.
* Waiting for unavailable dependencies.

### 🖆 Diagnose Timeouts

Inspect:

* Function duration.
* Maximum configured duration.
* Time spent in external requests.
* Database query execution time.
* Connection establishment time.
* Retry behavior.
* Cold-start duration.

Example Python timeout-aware request:

```python
import requests

def handler(event, context):
    response = requests.get(
        "https://api.example.com/health",
        timeout=(3, 10)
    )

    response.raise_for_status()

    return {
        "statusCode": response.status_code
    }
```

Setting connection and read timeouts prevents a request from waiting indefinitely.

### 🖆 Timeout Optimization

* Optimize database queries.
* Reduce unnecessary external requests.
* Use connection reuse where supported.
* Introduce bounded retries with backoff.
* Process large workloads in smaller batches.
* Move long-running workflows to orchestration services.
* Avoid unnecessary synchronous dependencies.
* Set timeout values based on measured execution requirements.

Increasing the function timeout alone does not resolve inefficient or blocked execution.

# 🗁 Memory and Concurrency Problems

### 🖆 Memory Exhaustion

Serverless functions often receive a configurable memory allocation.

Insufficient memory can cause:

* Out-of-memory errors.
* Process termination.
* Increased execution duration.
* Runtime crashes.
* Failure while processing large payloads.

Inspect memory usage and execution duration together.

For AWS Lambda:

```bash
aws lambda get-function-configuration \
  --function-name my-function \
  --query '{Memory:MemorySize,Timeout:Timeout,Runtime:Runtime}'
```

CloudWatch logs can include a report similar to:

```text
REPORT RequestId: example
Duration: 1250 ms
Billed Duration: 1300 ms
Memory Size: 512 MB
Max Memory Used: 480 MB
```

The maximum memory used helps determine whether the function is approaching its allocation limit.

### 🖆 Concurrency and Throttling

Concurrency represents the number of function invocations executing simultaneously.

Concurrency problems may occur when:

* Account concurrency quotas are exhausted.
* Reserved concurrency is too low.
* A downstream database cannot handle parallel requests.
* A queue delivers events faster than the function can process them.
* A sudden traffic spike increases invocation volume.

### 🖆 Diagnose AWS Lambda Concurrency

```bash
aws lambda get-function-concurrency \
  --function-name my-function
```

Inspect account-level concurrency:

```bash
aws lambda get-account-settings \
  --query 'AccountLimit'
```

Check CloudWatch metrics:

* ConcurrentExecutions.
* Throttles.
* Invocations.
* Duration.
* Errors.

### 🖆 Concurrency Optimization

* Configure reserved concurrency where appropriate.
* Use provisioned concurrency when predictable initialization latency matters.
* Apply queue-based buffering.
* Control event source batch size.
* Protect databases and external APIs.
* Implement backpressure.
* Monitor throttling and retry rates.

Concurrency should be designed around the capacity of downstream dependencies, not only the function's ability to execute.

# 🗁 Cold Start Problems

### 🖆 Understanding Cold Starts

A cold start occurs when a platform needs to initialize a new execution environment before processing an invocation.

Initialization may involve:

1. Allocating an execution environment.
2. Starting the runtime.
3. Loading application code.
4. Loading dependencies.
5. Executing initialization logic.
6. Processing the invocation.

Cold starts can increase latency, especially for latency-sensitive APIs.

### 🖆 Common Cold Start Causes

* Large deployment packages.
* Heavy dependencies.
* Expensive initialization logic.
* Large container images.
* Runtime initialization overhead.
* Network-dependent startup operations.
* Excessive connection initialization.

### 🖆 Cold Start Optimization

* Reduce package size.
* Remove unused dependencies.
* Use efficient runtime initialization.
* Avoid unnecessary startup network calls.
* Reuse connections when execution environments are reused.
* Measure initialization duration separately from invocation duration.
* Use provisioned or pre-warmed capacity when supported and justified.

```mermaid
flowchart TD
    A["Incoming Invocation"] --> B{"Execution Environment Available?"}
    B -->|Yes| C["Reuse Environment"]
    B -->|No| D["Create Environment"]
    D --> E["Initialize Runtime"]
    E --> F["Load Code and Dependencies"]
    F --> G["Execute Function"]
    C --> G
    G --> H["Return Result"]
```

# 🗁 Networking and VPC Problems

### 🖆 Common Networking Failures

Serverless functions may need access to private or public network resources.

Common failures include:

* Unable to connect to a database.
* Unable to access external APIs.
* DNS resolution errors.
* Connection timeouts.
* Incorrect subnet configuration.
* Missing NAT gateway.
* Security group restrictions.
* Firewall rules blocking traffic.
* Private endpoint configuration errors.

### 🖆 AWS Lambda VPC Troubleshooting

When a Lambda function is connected to a VPC, inspect:

* Selected VPC.
* Subnet availability.
* Security group outbound rules.
* Route tables.
* NAT gateway configuration.
* DNS resolution.
* Network ACLs.
* Database security group rules.

Inspect the configured VPC:

```bash
aws lambda get-function-configuration \
  --function-name my-function \
  --query 'VpcConfig'
```

A function placed in a private subnet generally requires an appropriate outbound path, such as a NAT gateway, to reach public internet endpoints.

A VPC-connected function also needs the correct routing and permissions to access private services.

### 🖆 Azure Networking Troubleshooting

Inspect:

* VNet integration.
* Subnet delegation.
* Network security groups.
* Route tables.
* Private DNS zones.
* Private endpoints.
* Firewall rules.

### 🖆 Google Cloud Networking Troubleshooting

Inspect:

* Serverless VPC Access connector or supported direct VPC egress configuration.
* Egress settings.
* Firewall rules.
* Routes.
* Cloud NAT where required.
* Private service connectivity.
* DNS configuration.

### 🖆 Network Diagnostic Strategy

```mermaid
flowchart TD
    A["Function Cannot Reach Service"] --> B["Verify Target Host and Port"]
    B --> C["Check DNS Resolution"]
    C --> D["Inspect Subnet and Routing"]
    D --> E["Inspect Firewall and Security Rules"]
    E --> F["Check NAT or Private Connectivity"]
    F --> G["Test Connection Again"]
    G --> H{"Connection Successful?"}
    H -->|Yes| I["Investigate Application Layer"]
    H -->|No| J["Review Network Logs and Flow Logs"]
```

# 🗁 Dependency and Layer Problems

### 🖆 Dependency Failures

Functions rely on libraries and runtime packages to execute application code.

Dependency failures may result from:

* Missing packages.
* Incorrect dependency versions.
* Incompatible runtime versions.
* Architecture mismatches.
* Missing native libraries.
* Incorrect module paths.
* Oversized deployment artifacts.

### 🖆 Python Dependency Example

Create a dependency file:

```text
requests==2.32.3
```

Install dependencies into a deployment directory:

```bash
mkdir package

python -m pip install \
  -r requirements.txt \
  -t package/
```

Copy the function source:

```bash
cp lambda_function.py package/
```

Create the archive:

```bash
cd package
zip -r ../function.zip .
```

The package should be built using a compatible Python runtime and target architecture.

### 🖆 Node.js Dependency Example

Install production dependencies:

```bash
npm install --omit=dev
```

Inspect the installed dependency tree:

```bash
npm ls --omit=dev
```

Package the application source and required production dependencies according to the target platform's deployment requirements.

### 🖆 Layer Troubleshooting

For platforms supporting dependency layers or shared packages, verify:

* The layer is attached to the correct function version.
* The layer supports the selected runtime.
* The architecture matches.
* The expected directory structure is used.
* The layer version is active.
* Dependency versions are compatible.

Avoid relying on a layer that was built for a different runtime or architecture.

# 🗁 Environment Variables and Secrets Problems

### 🖆 Configuration Failures

Environment variables commonly store:

* API endpoints.
* Database connection settings.
* Feature flags.
* Application environment names.
* Resource identifiers.
* Secret references.

Typical errors include:

* Missing environment variable.
* Incorrect variable name.
* Invalid value.
* Incorrect environment-specific configuration.
* Secret retrieval permission failure.
* Expired credentials.

### 🖆 Inspect AWS Lambda Environment Configuration

```bash
aws lambda get-function-configuration \
  --function-name my-function \
  --query 'Environment.Variables'
```

Avoid printing secret values in logs or exposing them in diagnostic output.

### 🖆 Configuration Validation

Example:

```python
import os

def handler(event, context):
    database_host = os.getenv("DATABASE_HOST")

    if not database_host:
        raise RuntimeError(
            "DATABASE_HOST is not configured"
        )

    return {
        "statusCode": 200,
        "message": "Configuration validated"
    }
```

### 🖆 Secrets Management Troubleshooting

If a function cannot retrieve a secret:

1. Verify the secret identifier.
2. Confirm the secret exists.
3. Inspect execution identity permissions.
4. Check encryption key permissions.
5. Verify network access to the secret service.
6. Check secret version and rotation state.
7. Inspect service audit logs.

Use managed secret services rather than hardcoding credentials into source code or deployment packages.

# 🗁 Logging and Monitoring Problems

### 🖆 Common Observability Problems

A function may fail without providing enough information to identify the cause.

Common issues include:

* Missing execution logs.
* Insufficient logging permissions.
* Incorrect log group configuration.
* Missing correlation identifiers.
* Unstructured log messages.
* No alerting for failures.
* Missing distributed tracing.

### 🖆 AWS Lambda Logging

Inspect recent log groups:

```bash
aws logs describe-log-groups \
  --log-group-name-prefix /aws/lambda/
```

Read recent events:

```bash
aws logs tail \
  /aws/lambda/my-function \
  --since 1h
```

Verify that the execution role can create log streams and publish log events.

### 🖆 Azure Functions Monitoring

Use Application Insights to inspect:

* Function execution traces.
* Exceptions.
* Request duration.
* Dependency failures.
* Invocation counts.
* Failed executions.

### 🖆 Google Cloud Functions Monitoring

Use Cloud Logging and Cloud Monitoring to inspect:

* Function execution logs.
* Request counts.
* Execution duration.
* Error counts.
* Resource utilization.
* Revision or deployment information.

### 🖆 Structured Logging

Example Python logger:

```python
import json
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)

def handler(event, context):
    logger.info(json.dumps({
        "event": "function_started",
        "request_id": context.aws_request_id
    }))

    try:
        result = {
            "status": "success"
        }

        logger.info(json.dumps({
            "event": "function_completed",
            "request_id": context.aws_request_id
        }))

        return result

    except Exception:
        logger.exception("Function execution failed")
        raise
```

Structured logs make it easier to filter events and correlate failures across services.

# 🗁 Provider-Specific Troubleshooting

### 🖆 AWS Lambda

Useful commands:

Inspect function details:

```bash
aws lambda get-function \
  --function-name my-function
```

Inspect configuration:

```bash
aws lambda get-function-configuration \
  --function-name my-function
```

Inspect versions and aliases:

```bash
aws lambda list-versions-by-function \
  --function-name my-function
```

Inspect event source mappings:

```bash
aws lambda list-event-source-mappings \
  --function-name my-function
```

Inspect asynchronous invocation configuration:

```bash
aws lambda get-function-event-invoke-config \
  --function-name my-function
```

Inspect recent logs:

```bash
aws logs tail \
  /aws/lambda/my-function \
  --since 30m
```

### 🖆 Azure Functions

Useful commands:

List function applications:

```bash
az functionapp list \
  --resource-group my-resource-group \
  --output table
```

Inspect an application:

```bash
az functionapp show \
  --name my-function-app \
  --resource-group my-resource-group
```

Inspect application settings:

```bash
az functionapp config appsettings list \
  --name my-function-app \
  --resource-group my-resource-group
```

Inspect application logs:

```bash
az webapp log tail \
  --name my-function-app \
  --resource-group my-resource-group
```

The availability of log streaming depends on the application's hosting configuration and logging setup.

### 🖆 Google Cloud Functions

Useful commands:

List functions:

```bash
gcloud functions list \
  --regions=REGION
```

Inspect a function:

```bash
gcloud functions describe FUNCTION_NAME \
  --gen2 \
  --region=REGION
```

Read function logs:

```bash
gcloud functions logs read FUNCTION_NAME \
  --gen2 \
  --region=REGION \
  --limit=50
```

Inspect recent Cloud Run revisions for a second-generation function:

```bash
gcloud run revisions list \
  --service=SERVICE_NAME \
  --region=REGION
```

Second-generation Google Cloud Functions use Cloud Run infrastructure. Some operational diagnostics therefore involve Cloud Run services and revisions.

# 🗁 Incident Response and Recovery

### 🖆 Function Incident Response

When a serverless function causes a production incident, prioritize restoring service while preserving evidence.

Recommended procedure:

1. Identify the affected function and trigger.
2. Determine the start time and impact.
3. Inspect invocation metrics and error rates.
4. Review recent deployments and configuration changes.
5. Identify the failing dependency or platform component.
6. Apply a safe recovery action.
7. Verify successful invocations.
8. Monitor retry queues and delayed events.
9. Document the root cause.

### 🖆 Recovery Options

| Incident | Recovery approach |
|---|---|
| Bad deployment | Roll back to a known-good version |
| Incorrect configuration | Restore validated settings |
| Permission failure | Correct the minimum required policy |
| Dependency failure | Deploy a compatible package |
| Database unavailable | Restore connectivity or fail over |
| Event backlog | Resolve consumer failure and process backlog |
| Throttling | Adjust concurrency and downstream capacity |
| Poison messages | Isolate failed messages and investigate |
| Regional service issue | Use an established recovery architecture |

### 🖆 Safe Rollback Strategy

A safe rollback should consider:

* Function version or revision.
* Trigger configuration.
* Environment variables.
* IAM permissions.
* Database schema compatibility.
* Event payload compatibility.
* Dependency versions.

Rolling back application code without considering configuration and schema changes can create a second incident.

# 🗁 Best Practices for Preventing Function Failures

### 🖆 Reliability

* Make event processing idempotent.
* Configure appropriate retry policies.
* Use dead-letter queues or failure destinations.
* Apply timeouts to external requests.
* Design for temporary dependency failures.
* Avoid assuming events are delivered exactly once.

### 🖆 Performance

* Monitor duration and initialization time.
* Optimize dependency packages.
* Select suitable memory and CPU resources.
* Reuse connections when supported.
* Control concurrency.
* Avoid unnecessarily expensive initialization.

### 🖆 Security

* Use least-privilege execution identities.
* Store credentials in managed secret services.
* Encrypt sensitive configuration.
* Restrict network access.
* Audit identity and resource permissions.
* Avoid logging secrets and sensitive payloads.

### 🖆 Observability

* Use structured logs.
* Capture correlation and request identifiers.
* Monitor errors, throttles, and duration.
* Configure meaningful alerts.
* Trace dependencies where supported.
* Maintain dashboards for critical functions.

### 🖆 Deployment

* Automate builds and deployments.
* Validate runtime and architecture compatibility.
* Use immutable artifacts.
* Test functions before production release.
* Use versioning and controlled traffic rollout.
* Maintain a tested rollback procedure.

# 🗁 Practical Labs

### 🖆 Lab: Diagnose a Handler Failure

Objective: Identify and resolve a serverless handler configuration problem.

Tasks:

1. Create a sample function.
2. Configure an incorrect handler name.
3. Deploy the function.
4. Invoke it.
5. Inspect the execution logs.
6. Identify the handler error.
7. Correct the handler configuration.
8. Invoke the function again.

Expected result: The function executes successfully after the handler is corrected.

### 🖆 Lab: Diagnose an IAM Permission Failure

Objective: Understand how execution permissions affect serverless functions.

Tasks:

1. Create a function that reads from a storage resource.
2. Assign an execution identity without read permission.
3. Invoke the function.
4. Inspect the authorization error.
5. Add the minimum required permission.
6. Invoke the function again.
7. Review the resulting audit records.

Expected result: The function can read the intended resource without receiving unnecessary permissions.

### 🖆 Lab: Troubleshoot Event Processing

Objective: Investigate failed event processing.

Tasks:

1. Create a queue-triggered function.
2. Send a valid event.
3. Send an event with an invalid payload.
4. Inspect function logs.
5. Identify the validation failure.
6. Configure appropriate retry and dead-letter behavior.
7. Test duplicate event delivery.
8. Implement idempotent processing.

Expected result: Valid events are processed, invalid events are isolated, and duplicate delivery does not repeat business operations.

### 🖆 Lab: Investigate a Timeout

Objective: Find the source of excessive function execution time.

Tasks:

1. Create a function that calls an external HTTP endpoint.
2. Configure a short request timeout.
3. Simulate a slow endpoint.
4. Inspect function duration and error logs.
5. Add bounded retries with backoff.
6. Optimize the request behavior.
7. Test successful and unsuccessful requests.

Expected result: The function handles slow dependencies without waiting indefinitely.

### 🖆 Lab: Diagnose Networking Failure

Objective: Understand private networking issues affecting serverless functions.

Tasks:

1. Deploy a function with private network access.
2. Attempt to connect to a private database.
3. Inspect subnet and security group configuration.
4. Verify DNS resolution.
5. Inspect route tables and network rules.
6. Correct the connectivity configuration.
7. Test the database connection again.

Expected result: The function can access the intended private resource through the configured network path.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is a serverless function invocation?
2. Why can a deployed function fail to execute?
3. What is the purpose of a function handler?
4. How do execution roles affect function behavior?
5. What is an event source mapping?
6. Why should event processing be idempotent?
7. What causes a function timeout?
8. How does concurrency throttling affect function execution?
9. What is a cold start?
10. Why can a VPC-connected function fail to access public endpoints?
11. What is the purpose of a dead-letter queue?
12. How can dependency architecture incompatibility cause runtime failures?
13. Which metrics help identify function performance problems?
14. Why should secrets not be stored directly in deployment packages?
15. What should be considered before rolling back a function deployment?

### 🖆 Practical Challenge

A production serverless function receives events from a message queue. Recently, its execution errors increased, message processing slowed down, and some events were delivered more than once.

Investigate the incident by:

1. Reviewing function execution logs.
2. Checking invocation and error metrics.
3. Inspecting queue backlog and delivery behavior.
4. Verifying execution permissions.
5. Checking timeout and memory configuration.
6. Reviewing downstream database performance.
7. Identifying duplicate-processing risks.
8. Implementing idempotency.
9. Reviewing retry and dead-letter configuration.
10. Testing the recovery procedure.

Expected outcome: A reliable event-processing function with observable execution, controlled retries, and safe handling of duplicate messages.
