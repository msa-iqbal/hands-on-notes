# Function Security

Function security focuses on protecting serverless functions, their execution environments, permissions, dependencies, configurations, and interactions with external services.

Serverless functions execute application logic in managed cloud environments. Although the cloud provider manages the underlying infrastructure, developers must secure the function code and its access to other resources.

A compromised function can expose sensitive data, misuse cloud permissions, invoke unauthorized services, or become an entry point for attacks against the wider application.

This document covers the security practices required to develop, deploy, and operate serverless functions securely.

# 🗁 Function Security Architecture

A secure function execution flow validates incoming requests, checks permissions, retrieves required secrets, and accesses only authorized resources.

```mermaid
flowchart TD
    A["Event or Request"] --> B["Event Source Validation"]
    B --> C["Input Validation"]
    C --> D["Function Authentication and Authorization"]
    D --> E["Serverless Function"]
    E --> F["Secrets Manager"]
    E --> G["Authorized Database"]
    E --> H["Authorized External Service"]
    E --> I["Security Logging"]
    I --> J["Monitoring and Alerting"]
```

Each stage protects a different part of the execution process.

# 🗁 Function Execution Identity

A function execution identity represents the permissions available to a function while it runs.

Depending on the cloud provider, this may be called:

* Execution role.
* Service account.
* Managed identity.
* Workload identity.
* Function identity.

The execution identity determines which cloud resources the function can access.

For example, a function that processes uploaded documents may require permission to:

* Read objects from a specific storage location.
* Write processed results to another location.
* Retrieve a particular secret.
* Publish processing results to a message queue.

It should not automatically receive administrator privileges or unrestricted access to every storage bucket.

# 🗁 Least Privilege for Functions

The least privilege principle limits a function to the permissions required for its specific responsibilities.

Consider an application with three functions:

| Function | Required Permissions |
|---|---|
| User Reader | Read user records |
| User Writer | Create and update user records |
| Report Generator | Read reporting data and write generated reports |

Using separate identities prevents one function from automatically inheriting the permissions of another.

```mermaid
flowchart TD
    A["Serverless Application"] --> B["User Reader"]
    A --> C["User Writer"]
    A --> D["Report Generator"]
    B --> E["Read Permission"]
    C --> F["Create and Update Permissions"]
    D --> G["Read and Report Write Permissions"]
```

# 🗁 Authentication and Authorization

Functions may be invoked by users, APIs, queues, event sources, schedulers, or other cloud services.

Authentication verifies the identity of the invoking party.

Authorization determines whether the invocation or requested operation is permitted.

Common mechanisms include:

* IAM-based service authentication.
* OAuth 2.0.
* OpenID Connect.
* JSON Web Tokens.
* Managed identities.
* Signed requests.
* Mutual TLS.

Do not assume that a request is trusted merely because it reaches a function through an internal application component.

# 🗁 Event Source Validation

Event-driven functions must verify that incoming events originate from expected sources.

Examples include:

* Object storage notifications.
* Queue messages.
* Database change events.
* Event bus messages.
* Scheduled events.
* External webhooks.

Security controls should verify the source identity, expected event type, resource identifiers, and relevant authorization context.

For external webhooks, use signature verification and replay protection where supported.

# 🗁 Input Validation

Every externally influenced input should be treated as untrusted.

Validate:

* Data types.
* Required fields.
* String lengths.
* Numeric ranges.
* File formats.
* Object identifiers.
* Enumerated values.
* Nested data structures.

For example, a function accepting a user identifier should verify its format and ensure that the caller is authorized to access that user's records.

Avoid relying exclusively on client-side validation.

# 🗁 Injection Prevention

Injection attacks occur when untrusted input changes how an application interprets a command or query.

Common examples include:

* SQL injection.
* NoSQL injection.
* Command injection.
* Template injection.
* Server-side request forgery through unsafe URL handling.

Recommended protections include:

* Parameterized database queries.
* Strict input validation.
* Safe APIs instead of shell commands.
* Avoiding dynamic query construction from untrusted values.
* Restricting outbound network destinations.
* Applying appropriate output encoding.

# 🗁 Secrets Management

Functions frequently need credentials to access databases, APIs, and external services.

Examples include:

* Database passwords.
* API tokens.
* OAuth client secrets.
* Private keys.
* Encryption credentials.

Store secrets in managed secret services rather than embedding them in source code or deployment packages.

A secure implementation should:

1. Retrieve secrets through an authorized identity.
2. Limit access to the specific secret required.
3. Avoid printing secret values in logs.
4. Rotate credentials according to policy.
5. Handle secret retrieval failures safely.
6. Revoke compromised credentials promptly.

# 🗁 Environment Variable Security

Environment variables are commonly used to configure serverless functions.

Typical configuration values include:

* Application environment.
* Database endpoint.
* Service URL.
* Feature flags.
* Runtime configuration.
* Secret references.

Environment variables are not inherently a secure secret store. Access to function configuration, deployment packages, logs, and debugging tools must be controlled.

Prefer referencing secrets through a managed secret service or supported secure configuration mechanism.

# 🗁 Dependency Security

Function packages often contain third-party libraries and runtime dependencies.

A vulnerable package may expose the function to remote code execution, data disclosure, or other attacks.

Recommended practices include:

* Use trusted package repositories.
* Pin dependency versions where appropriate.
* Scan dependencies for known vulnerabilities.
* Remove unused libraries.
* Update dependencies regularly.
* Review package integrity.
* Protect build and deployment pipelines.
* Track dependencies through a software bill of materials when appropriate.

# 🗁 Execution Environment Security

A serverless execution environment may be reused for multiple invocations, depending on the platform.

This creates important security considerations.

Avoid:

* Keeping user-specific sensitive data in reusable global variables.
* Assuming memory is cleared between invocations.
* Storing credentials in temporary files unnecessarily.
* Exposing internal execution details through error responses.
* Trusting temporary storage as durable storage.

Separate invocation-specific state from reusable application configuration.

# 🗁 Temporary Storage Security

Some serverless platforms provide temporary local storage for function execution.

It may be useful for:

* File processing.
* Temporary downloads.
* Intermediate calculations.
* Generated artifacts before upload.

Temporary storage is not a substitute for durable storage.

Protect sensitive temporary files, restrict file permissions where possible, and remove unnecessary data after processing.

# 🗁 Function Concurrency and Abuse Protection

Serverless platforms can create additional function instances as invocation volume increases.

Uncontrolled traffic can increase costs, exhaust downstream resources, or create denial-of-service conditions.

Common protections include:

* Function concurrency limits.
* API rate limiting.
* Request quotas.
* Authentication requirements.
* Queue buffering.
* Request size limits.
* Timeouts.
* Downstream connection limits.
* Traffic monitoring.

Concurrency controls should be designed together with database capacity and external service limits.

# 🗁 Network Security

Functions may communicate with databases, APIs, storage services, and other internal resources.

Protect these connections through:

* TLS encryption.
* Private connectivity where appropriate.
* Restricted outbound access.
* Firewall policies.
* Network segmentation.
* Secure DNS configuration.
* Service authentication.
* Controlled access to metadata endpoints.

Avoid granting broad network access without a clear application requirement.

# 🗁 Error Handling and Information Disclosure

Errors can unintentionally expose sensitive information.

Avoid returning:

* Stack traces.
* Database connection strings.
* Internal network addresses.
* Secret values.
* Detailed infrastructure configuration.
* Sensitive request payloads.

Return appropriate error responses to callers while preserving useful diagnostic information in protected logs.

# 🗁 Logging and Auditing

Function logs help identify suspicious activity and investigate security incidents.

Useful security events include:

* Authentication failures.
* Authorization failures.
* Unexpected invocation sources.
* Invalid input attempts.
* Secret access failures.
* Unusual request patterns.
* Permission changes.
* Function execution errors.

Use structured logging and correlation identifiers to connect related operations.

Never log passwords, access tokens, private keys, or unnecessary sensitive data.

# 🗁 Deployment Security

A secure function requires a secure build and deployment process.

Important controls include:

* Protected source repositories.
* Reviewed code changes.
* Dependency scanning.
* Automated security testing.
* Signed or verified deployment artifacts where supported.
* Restricted deployment permissions.
* Separate development, staging, and production environments.
* Infrastructure as Code reviews.
* Deployment auditing.
* Rollback procedures.

Deployment credentials should have only the permissions necessary to deploy the intended application resources.

# 🗁 AWS Lambda Security Example

A typical AWS Lambda security configuration includes:

* A dedicated execution role.
* IAM policies scoped to required resources.
* AWS Secrets Manager or Systems Manager Parameter Store for configuration secrets.
* AWS KMS for supported encryption operations.
* CloudWatch Logs for execution logging.
* AWS CloudTrail for relevant account and API auditing.
* API Gateway authorization where functions expose HTTP endpoints.
* Resource-based policies to control permitted invocation sources.

Example IAM policy concept for reading objects from a specific S3 bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::example-documents/incoming/*"
    }
  ]
}
```

This example grants object-read permission only for the specified object path. The bucket name and resource path must match the actual deployment.

# 🗁 Security Testing Checklist

* [ ] Each function has a dedicated execution identity where appropriate.
* [ ] Permissions follow least privilege.
* [ ] Invocation sources are restricted.
* [ ] Incoming events and request data are validated.
* [ ] Database queries use safe parameterization.
* [ ] Secrets are stored outside source code.
* [ ] Dependencies are scanned and maintained.
* [ ] Sensitive data is not exposed in logs.
* [ ] Temporary data is handled securely.
* [ ] Network access is restricted where appropriate.
* [ ] Concurrency and request limits are configured.
* [ ] Deployment permissions are restricted.
* [ ] Security monitoring and alerts are enabled.

# 🗁 Practical Lab: Secure a Serverless Function

**Objective:** Build a function that reads records from a managed database using restricted permissions.

**Tasks:**

1. Create a serverless function.
2. Assign a dedicated execution identity.
3. Grant read access to one specific database resource.
4. Store the database credential in a managed secrets service if credentials are required.
5. Configure the function to retrieve the secret securely.
6. Validate incoming request parameters.
7. Implement parameterized database queries.
8. Return generic errors to external callers.
9. Log security-relevant events without exposing sensitive data.
10. Test that unauthorized database operations are rejected.

**Expected Result:**

A function that can perform its intended operation while being prevented from accessing unrelated resources.

# 🗁 Common Mistakes

* Giving every function administrator-level permissions.
* Reusing the same execution identity across unrelated workloads.
* Trusting every event without validating its origin.
* Storing passwords directly in environment variables without appropriate protection.
* Logging sensitive request and response data.
* Ignoring dependency vulnerabilities.
* Assuming execution environments are always isolated between invocations at the application-state level.
* Allowing unrestricted outbound network communication.
* Ignoring concurrency-related abuse.
* Deploying functions with overly broad permissions.

# 🗁 Knowledge Check

1. What is a function execution identity?
2. Why should functions follow the least privilege principle?
3. What is the difference between authentication and authorization?
4. Why must event sources be validated?
5. How can parameterized queries prevent SQL injection?
6. Why should secrets be stored in a managed secrets service?
7. What security risks can arise from reused execution environments?
8. How can concurrency limits help protect a serverless application?
9. Why should sensitive information be excluded from function logs?
10. Which security checks should be included in a function deployment pipeline?

# 🗁 Summary

Function security protects the execution logic, identity, configuration, dependencies, and resource access of serverless workloads.

A secure function uses least-privilege permissions, validates incoming events, protects secrets, handles data safely, limits unnecessary access, and produces useful security telemetry.

Security must be integrated throughout the function lifecycle, from development and deployment to execution and incident response.
