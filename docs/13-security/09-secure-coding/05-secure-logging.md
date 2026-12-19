# Secure Logging

Secure logging is the practice of recording application events, security activities, errors, and operational information without exposing sensitive data or creating additional security vulnerabilities.

Logs are essential for debugging, monitoring, auditing, incident response, and understanding application behavior.

However, logs can also become a security weakness when they contain credentials, authentication tokens, personal information, or attacker-controlled content.

A secure logging strategy must balance observability with confidentiality, integrity, availability, and accountability.

# 🗁 What Is Secure Logging?

Secure logging ensures that application events are recorded accurately, consistently, and safely.

A well-designed logging system should:

* Capture important application and security events.
* Avoid recording sensitive information.
* Protect logs from unauthorized access and modification.
* Provide enough context for investigation.
* Support monitoring and incident response.
* Prevent attackers from manipulating log entries.
* Apply appropriate retention and deletion policies.

Example of an unsafe log:

```text
2026-12-03 10:30:15
User login failed
Email: user@example.com
Password: MySecretPassword123
Access Token: eyJhbGciOi...
```

A safer log:

```json
{
  "timestamp": "2026-12-03T10:30:15.000Z",
  "level": "warn",
  "event": "LOGIN_FAILED",
  "userId": "usr_123",
  "requestId": "req_456",
  "reason": "INVALID_CREDENTIALS"
}
```

The second example records useful diagnostic information without exposing the password or authentication token.

# 🗁 Why Secure Logging Matters

Improper logging can introduce several security risks.

| Risk | Description |
|---|---|
| Credential exposure | Passwords, tokens, or API keys appear in logs |
| Personal data leakage | Sensitive user information is unnecessarily recorded |
| Log injection | Attackers manipulate log content through crafted input |
| Unauthorized access | Untrusted users can read log files |
| Log tampering | Attackers modify or delete security evidence |
| Excessive retention | Sensitive information remains available longer than necessary |
| Denial of service | Excessive log generation consumes storage or processing resources |
| Insufficient monitoring | Important security events are not recorded |

# 🗁 Security Events to Log

Applications should record events that help administrators detect suspicious activity and investigate incidents.

Common security events include:

| Event | Useful information |
|---|---|
| Successful login | User ID, timestamp, authentication method |
| Failed login | Account identifier where appropriate, timestamp, failure category |
| Logout | User ID, session termination event |
| Password change | User ID, timestamp, result |
| Password reset | User ID, request result, timestamp |
| MFA challenge | User ID, challenge result |
| Authorization failure | User ID, requested action, resource identifier |
| Role modification | Actor, target user, changed role |
| Account lockout | Account identifier, reason |
| API key creation | Key identifier, actor, timestamp |
| API key revocation | Key identifier, actor, timestamp |
| Administrative operation | Actor, action, target resource |
| Configuration change | Actor, affected setting, result |
| Security policy violation | Event category, relevant request context |

Avoid recording secrets or unnecessary personal data as part of these events.

# 🗁 Sensitive Information That Must Not Be Logged

Certain information should never appear in ordinary application logs.

Examples include:

* Plaintext passwords.
* Password hashes unless explicitly required for a tightly controlled security investigation.
* Access tokens.
* Refresh tokens.
* Session cookies.
* Authorization headers.
* API keys.
* Private cryptographic keys.
* Database passwords.
* Payment card security codes.
* Full payment card details.
* Recovery codes.
* MFA secrets.
* Sensitive personal information without a justified purpose.

Example of dangerous request logging:

```typescript
logger.info("Incoming request", {
  headers: req.headers,
  body: req.body
});
```

This can accidentally capture credentials, cookies, tokens, and private user data.

Prefer recording only explicitly selected fields:

```typescript
logger.info("Incoming request", {
  method: req.method,
  path: req.path,
  requestId: req.requestId
});
```

# 🗁 Structured Logging

Structured logging stores log entries as machine-readable records, commonly JSON.

Instead of writing unstructured messages:

```text
User login failed for user 123
```

Use a structured event:

```json
{
  "timestamp": "2026-12-03T10:30:15.000Z",
  "level": "warn",
  "event": "LOGIN_FAILED",
  "userId": "123",
  "requestId": "req-456",
  "ipAddress": "203.0.113.10"
}
```

Structured logging provides several advantages:

* Easy searching and filtering.
* Consistent field names.
* Better integration with monitoring platforms.
* Easier aggregation across distributed services.
* More reliable alerting and reporting.
* Improved automated analysis.

# 🗁 Log Levels

Log levels classify events according to their severity and purpose.

| Level | Purpose | Example |
|---|---|---|
| fatal | Application cannot continue safely | Critical startup failure |
| error | Operation failed | Database operation failure |
| warn | Unexpected or suspicious condition | Repeated failed login attempts |
| info | Important application activity | User successfully authenticated |
| debug | Diagnostic information | Service execution details |
| trace | Highly detailed execution information | Function-level tracing |

Not every logging library supports every level. Use the levels supported by the chosen logging framework and establish consistent application-wide conventions.

Avoid logging everything at `error` level. Doing so makes real incidents harder to identify.

# 🗁 Logging with Node.js

Node.js applications can use structured logging libraries such as Pino or Winston.

Example using Pino:

```typescript
import pino from "pino";

const logger = pino({
  level: process.env.LOG_LEVEL ?? "info",
  redact: {
    paths: [
      "password",
      "token",
      "accessToken",
      "refreshToken",
      "authorization",
      "req.headers.authorization",
      "req.headers.cookie"
    ],
    censor: "[REDACTED]"
  }
});

logger.info({
  event: "APPLICATION_STARTED",
  service: "user-api"
});
```

Example application event:

```typescript
logger.warn({
  event: "LOGIN_FAILED",
  userId: "usr_123",
  requestId: "req_456"
});
```

Redaction is a defense-in-depth mechanism. It should not replace careful selection of fields before logging.

# 🗁 Logging in Express Applications

Express applications should log request metadata without blindly recording complete request objects.

Example middleware:

```typescript
import { randomUUID } from "node:crypto";
import { Request, Response, NextFunction } from "express";
import logger from "./logger";

export function requestLogger(
  req: Request,
  res: Response,
  next: NextFunction
) {
  const requestId = randomUUID();

  req.requestId = requestId;

  const startTime = process.hrtime.bigint();

  res.on("finish", () => {
    const durationMs =
      Number(process.hrtime.bigint() - startTime) / 1e6;

    logger.info({
      event: "HTTP_REQUEST_COMPLETED",
      requestId,
      method: req.method,
      path: req.path,
      statusCode: res.statusCode,
      durationMs
    });
  });

  next();
}
```

Register the middleware before application routes:

```typescript
app.use(requestLogger);
```

For distributed systems, request identifiers can be propagated through trusted service boundaries to correlate related operations.

If an application accepts an externally supplied correlation ID, validate its format and length before using it. Do not trust arbitrary client-provided values.

# 🗁 Log Injection

Log injection occurs when attacker-controlled input is written into logs without appropriate handling.

For example, an attacker submits:

```text
admin
2026-12-03 LOGIN_SUCCESS user=root
```

If the application writes this input directly into a plain-text log, the attacker may create misleading entries.

Unsafe implementation:

```typescript
logger.info(`Login failed for ${req.body.username}`);
```

Safer implementation:

```typescript
logger.warn({
  event: "LOGIN_FAILED",
  username: String(req.body.username).slice(0, 100)
});
```

Structured logging helps separate fields from message formatting, but it does not automatically eliminate every log injection risk.

Additional controls include:

* Validate field lengths.
* Sanitize or encode control characters when writing text-based logs.
* Avoid concatenating untrusted values into log messages.
* Use trusted event identifiers.
* Restrict the fields that can enter security logs.
* Protect downstream log viewers against unsafe HTML rendering.

# 🗁 Log Redaction and Masking

Redaction removes sensitive information from logs. Masking replaces sensitive portions with a partially visible representation.

Example:

```typescript
function maskEmail(email: string): string {
  const [localPart, domain] = email.split("@");

  if (!localPart || !domain) {
    return "[REDACTED]";
  }

  return `${localPart.slice(0, 2)}***@${domain}`;
}

console.log(maskEmail("muhammad@example.com"));
```

Possible output:

```text
mu***@example.com
```

For secrets, complete redaction is generally preferable to partial masking.

Example:

```typescript
function redactSecret(value: string): string {
  return value ? "[REDACTED]" : "";
}
```

Redaction should happen before data reaches the logging destination whenever possible.

# 🗁 Log Storage and Access Control

Logs frequently contain operational details and security-related metadata. Their storage must be protected.

Recommended controls:

* Store logs outside publicly accessible web directories.
* Restrict log access using least-privilege permissions.
* Separate application permissions from log administration permissions.
* Encrypt logs in transit.
* Encrypt stored logs where appropriate.
* Protect log storage against unauthorized modification.
* Use centralized logging for distributed applications.
* Monitor access to sensitive log repositories.
* Maintain backups according to recovery requirements.

For Linux systems, file permissions can restrict access:

```bash
chmod 640 application.log
```

A dedicated service account and appropriately configured group ownership should control access to the file.

Do not assume file permissions alone provide sufficient protection against privileged attackers or compromised hosts.

# 🗁 Log Integrity and Tamper Protection

Attackers may attempt to delete, modify, or forge logs to hide malicious activity.

Log integrity controls help preserve trustworthy evidence.

Useful approaches include:

* Centralized remote log collection.
* Restricted write and administrative permissions.
* Append-only storage where appropriate.
* Immutable retention policies.
* Cryptographic integrity verification.
* Monitoring for unexpected log deletion or gaps.
* Separation of logging infrastructure from application infrastructure.

A common architecture forwards application logs to a dedicated logging service:

```mermaid
flowchart TD
    A["Application Services"] --> B["Log Agent"]
    B --> C["Secure Transport"]
    C --> D["Central Log Platform"]
    D --> E["Access-Controlled Storage"]
    D --> F["Search and Analysis"]
    D --> G["Security Alerts"]
    E --> H["Retention and Backup"]
```

Centralized logging makes it harder for an attacker who compromises one application server to erase all evidence of an incident.

# 🗁 Log Rotation and Retention

Applications can generate large amounts of log data. Without proper management, logs may consume available storage and cause service disruption.

Log rotation divides log data into manageable files based on size, time, or another configured policy.

Example using Linux logrotate:

```text
/var/log/myapp/application.log {
    daily
    rotate 14
    compress
    missingok
    notifempty
    create 0640 myapp myapp
}
```

This example rotates logs daily and retains up to 14 rotated files.

Retention policies should consider:

* Security investigation requirements.
* Business and operational needs.
* Applicable legal requirements.
* Privacy obligations.
* Storage capacity.
* Data minimization.
* Secure deletion requirements.

Longer retention is not automatically better. Keep data only as long as there is a justified need.

# 🗁 Audit Logging

Audit logs record important actions that affect system security, configuration, data, or permissions.

They are especially important in administrative applications and systems handling sensitive information.

An audit record should generally capture:

| Field | Description |
|---|---|
| Timestamp | When the action occurred |
| Actor | User or service performing the action |
| Action | Operation performed |
| Target | Resource affected |
| Outcome | Success or failure |
| Source | Relevant client or service context |
| Request ID | Correlation identifier |
| Changes | Appropriate summary of modifications |

Example:

```json
{
  "timestamp": "2026-12-03T11:00:00.000Z",
  "event": "ROLE_UPDATED",
  "actorId": "admin_01",
  "targetUserId": "user_42",
  "previousRole": "viewer",
  "newRole": "editor",
  "outcome": "SUCCESS",
  "requestId": "req-789"
}
```

Audit logs should not contain passwords, tokens, or complete confidential records.

For high-assurance systems, consider independently protected audit storage and controls that prevent ordinary application operators from silently modifying audit history.

# 🗁 Security Monitoring and Alerting

Logging records events, while monitoring analyzes those events to identify operational problems and suspicious activity.

Examples of useful security alerts:

* Repeated authentication failures.
* Login attempts from unusual locations.
* Privilege escalation.
* Unexpected administrative changes.
* Access to restricted resources.
* Repeated authorization failures.
* Sudden increases in API error rates.
* Unusual application traffic.
* Logging pipeline interruptions.
* Unexpected changes to critical configuration.

A simple conceptual monitoring workflow:

```mermaid
flowchart TD
    A["Collect Application Logs"] --> B["Normalize Events"]
    B --> C["Analyze Event Patterns"]
    C --> D{"Suspicious Activity?"}
    D -->|"No"| E["Continue Monitoring"]
    D -->|"Yes"| F["Generate Alert"]
    F --> G["Security Investigation"]
    G --> H["Incident Response"]
    H --> I["Document Findings"]
```

Alerts should be based on meaningful detection rules. Excessive false positives can cause alert fatigue.

# 🗁 Logging in Distributed Systems

In microservices and distributed architectures, a single user request may pass through several services.

Without correlation identifiers, troubleshooting and security investigations become difficult.

Example:

```text
API Gateway
    requestId: req-123
        |
        v
User Service
    requestId: req-123
        |
        v
Order Service
    requestId: req-123
        |
        v
Payment Service
    requestId: req-123
```

Each service should preserve the trusted correlation context when forwarding requests.

Distributed tracing systems can complement logs by recording relationships between operations across services.

Useful observability concepts include:

* Correlation IDs.
* Trace IDs.
* Span IDs.
* Structured event metadata.
* Centralized log aggregation.
* Distributed tracing.
* Metrics and alerting.

Do not use sensitive information as a correlation identifier.

# 🗁 Logging and Privacy

Logs may contain personal data, even when the application does not explicitly intend to collect it.

Examples include:

* Email addresses.
* IP addresses.
* User identifiers.
* Device identifiers.
* Search terms.
* Request paths containing personal information.
* User-agent strings.

Apply data minimization and purpose limitation.

Recommended practices:

1. Record only information required for a defined operational or security purpose.
2. Avoid placing personal data in URLs where it may be recorded by infrastructure.
3. Mask or pseudonymize identifiers when full values are unnecessary.
4. Restrict access to personal information in logs.
5. Define appropriate retention periods.
6. Protect exported log files.
7. Review logging configurations for accidental data collection.

Pseudonymization does not make personal information anonymous. Re-identification may remain possible.

# 🗁 Testing Secure Logging

Secure logging requires automated and manual testing.

Important test scenarios include:

* Passwords never appear in logs.
* Authorization headers are redacted.
* Cookies and session identifiers are not recorded.
* API keys and tokens are excluded.
* User-controlled input cannot forge log entries.
* Log messages remain structured when special characters are supplied.
* Unauthorized users cannot access log storage.
* Log rotation works correctly.
* Logging failures do not silently hide critical security events.
* Sensitive audit records remain protected.
* Monitoring detects expected security events.

Example redaction test:

```typescript
import { describe, expect, it } from "vitest";

function redact(input: Record<string, unknown>) {
  const sensitiveFields = [
    "password",
    "accessToken",
    "refreshToken"
  ];

  const result = { ...input };

  for (const field of sensitiveFields) {
    if (field in result) {
      result[field] = "[REDACTED]";
    }
  }

  return result;
}

describe("Log redaction", () => {
  it("removes sensitive fields", () => {
    const result = redact({
      userId: "user_123",
      password: "secret",
      accessToken: "token-value"
    });

    expect(result.password).toBe("[REDACTED]");
    expect(result.accessToken).toBe("[REDACTED]");
    expect(result.userId).toBe("user_123");
  });
});
```

This is a basic example. Production redaction should handle nested objects, arrays, headers, serialized payloads, and other possible secret locations.

# 🗁 Secure Logging Best Practices

1. Use structured logging with consistent field names.
2. Never log plaintext passwords, tokens, API keys, or private keys.
3. Apply redaction before sending data to log destinations.
4. Avoid logging complete HTTP requests and responses by default.
5. Record authentication and authorization events.
6. Use appropriate log levels.
7. Protect log files with least-privilege access controls.
8. Forward important logs to centralized infrastructure.
9. Protect logs against tampering and unauthorized deletion.
10. Configure log rotation and retention policies.
11. Prevent log injection through careful handling of untrusted input.
12. Use correlation IDs for distributed request tracking.
13. Apply data minimization and privacy controls.
14. Monitor logs for suspicious patterns.
15. Test logging behavior as part of security testing.
16. Ensure logging failures are observable and handled appropriately.

# 🗁 Key Takeaways

* Logs are valuable security assets and potential sources of sensitive information leakage.
* Secure logging requires careful event selection, redaction, and access control.
* Structured logging improves searchability and incident investigation.
* Authentication, authorization, and administrative activities should be auditable.
* Centralized logging and integrity controls help preserve security evidence.
* Retention policies should balance operational requirements with privacy.
* Monitoring and alerting turn recorded events into actionable security intelligence.

Secure logging provides the visibility needed to operate and defend software systems while ensuring that the logging infrastructure does not become another attack surface.
