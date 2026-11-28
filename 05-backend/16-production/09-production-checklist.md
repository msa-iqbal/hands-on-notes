# Production Checklist

A **Production Checklist** is a structured set of requirements used to verify that an application is ready to operate reliably, securely, and efficiently in a live environment.

Production readiness goes beyond successfully deploying an application.

A backend application must be prepared to handle:

* Real user traffic.
* Unexpected failures.
* Security threats.
* Database outages.
* Infrastructure limitations.
* Traffic spikes.
* Data loss scenarios.
* Dependency failures.
* Operational incidents.
* Future updates and maintenance.

A production checklist helps teams identify missing requirements before they become production incidents.

# 🗁 Production Readiness Areas

A production-ready backend should cover several operational areas.

```text
              Production Readiness
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
      Security      Reliability    Performance
        │              │              │
        ├──────────────┼──────────────┤
        ▼              ▼              ▼
    Monitoring      Deployment     Database
        │              │              │
        ├──────────────┼──────────────┤
        ▼              ▼              ▼
   Configuration    Recovery       Operations
```

The objective is to ensure that every important part of the system has been considered.

# 🗁 Application Configuration

Production configuration must be predictable, validated, and secure.

Checklist:

* [ ] Production environment is explicitly configured.
* [ ] Required environment variables are validated at startup.
* [ ] Default development credentials are removed.
* [ ] Debug mode is disabled.
* [ ] Stack traces are not exposed to clients.
* [ ] Configuration is separated from application source code.
* [ ] Secrets are stored in a secure secrets manager.
* [ ] Configuration changes are controlled and documented.
* [ ] Application port and host settings are correct.
* [ ] Runtime and dependency versions are pinned or controlled.
* [ ] Time zone behavior is explicitly defined where relevant.
* [ ] Application defaults are reviewed for production safety.

Example:

```typescript
const requiredVariables = [
  "DATABASE_URL",
  "JWT_SECRET",
  "NODE_ENV",
];

for (const variable of requiredVariables) {
  if (!process.env[variable]) {
    throw new Error(
      `Missing required environment variable: ${variable}`,
    );
  }
}

if (process.env.NODE_ENV !== "production") {
  throw new Error(
    "This configuration requires production mode",
  );
}
```

In a real application, use a configuration validation library or schema to validate types, formats, and allowed values.

# 🗁 Security Checklist

Security should be considered throughout the application rather than added only before deployment.

**Authentication**

* [ ] Passwords are hashed using a suitable password-hashing algorithm.
* [ ] Authentication endpoints are rate-limited.
* [ ] Access tokens have appropriate expiration.
* [ ] Refresh-token handling is secure.
* [ ] Session identifiers are protected.
* [ ] Account recovery workflows are protected.
* [ ] Multi-factor authentication is available where required.
* [ ] Sensitive authentication events are logged.

**Authorization**

* [ ] Every protected endpoint checks authorization.
* [ ] Resource ownership is verified.
* [ ] Role-based permissions are enforced.
* [ ] Privilege escalation is prevented.
* [ ] Administrative operations require appropriate permissions.
* [ ] Access is denied by default when permissions are missing.

**Input Validation**

* [ ] Request bodies are validated.
* [ ] Query parameters are validated.
* [ ] URL parameters are validated.
* [ ] File uploads are restricted and validated.
* [ ] Request size limits are configured.
* [ ] SQL and NoSQL injection protections are implemented.
* [ ] Output encoding is appropriate for the response context.

**Transport Security**

* [ ] HTTPS is enabled.
* [ ] TLS certificates are valid.
* [ ] Secure cookie settings are configured.
* [ ] Sensitive internal communication is protected where required.
* [ ] HTTP redirects to HTTPS where appropriate.

**Application Security**

* [ ] Security headers are configured.
* [ ] CORS allows only intended origins.
* [ ] CSRF protections are implemented where applicable.
* [ ] Rate limiting is enabled.
* [ ] Error responses do not expose internal details.
* [ ] Sensitive data is not written to logs.
* [ ] Dependencies are reviewed for vulnerabilities.

# 🗁 Secrets Management

Secrets include credentials and other sensitive values required by an application.

Examples:

* Database passwords.
* API keys.
* JWT signing keys.
* OAuth client secrets.
* Cloud access credentials.
* Private keys.
* Encryption keys.

Checklist:

* [ ] No secrets are committed to source control.
* [ ] Production secrets are stored outside application code.
* [ ] Access to secrets is restricted.
* [ ] Secret rotation procedures exist.
* [ ] Exposed credentials can be revoked.
* [ ] Secrets are not printed in logs.
* [ ] Development and production credentials are separate.
* [ ] CI/CD secrets are protected.
* [ ] Secret access is auditable.

Useful approaches include:

* Cloud provider secret managers.
* HashiCorp Vault.
* Kubernetes Secrets with appropriate encryption and access controls.
* Environment injection from a secure deployment platform.

Environment variables are a configuration delivery mechanism, not a complete secrets-management strategy by themselves.

# 🗁 Database Readiness

The database is often one of the most critical production dependencies.

Checklist:

* [ ] Production database is configured.
* [ ] Database credentials are secure.
* [ ] Database access is restricted.
* [ ] Connection pooling is configured.
* [ ] Connection limits are understood.
* [ ] Query timeouts are configured where appropriate.
* [ ] Slow queries are monitored.
* [ ] Database indexes are reviewed.
* [ ] Transactions are used appropriately.
* [ ] Database migrations are tested.
* [ ] Migration compatibility is reviewed.
* [ ] Backups are automated.
* [ ] Backup restoration is tested.
* [ ] Database storage capacity is monitored.
* [ ] Replication health is monitored where applicable.
* [ ] Database recovery procedures are documented.

**Connection Pool Planning**

When multiple application instances connect to the same database, connection limits must be considered.

Example:

```text
Application Instances: 4
Maximum Connections per Instance: 20

Potential Application Connections:
4 × 20 = 80
```

The database must also reserve connections for administrative operations, monitoring, migrations, and other clients.

# 🗁 Database Backup and Recovery

Backups protect against accidental deletion, corruption, infrastructure failures, and other data-loss events.

Checklist:

* [ ] Backup frequency is defined.
* [ ] Backup retention is configured.
* [ ] Backups are stored separately from the primary database.
* [ ] Backup access is restricted.
* [ ] Backups are encrypted where appropriate.
* [ ] Backup completion is monitored.
* [ ] Restoration procedures are documented.
* [ ] Restore tests are performed regularly.
* [ ] Recovery objectives are defined.

Two important recovery concepts are:

**Recovery Point Objective (RPO)**

The maximum acceptable amount of data loss measured in time.

Example:

```text
RPO: 15 minutes

The recovery process should lose no more than
approximately 15 minutes of data.
```

**Recovery Time Objective (RTO)**

The target maximum time required to restore service after an incident.

Example:

```text
RTO: 1 hour

The service should be restored within one hour.
```

RPO and RTO should be defined according to business requirements.

# 🗁 API Readiness

Production APIs should be predictable, secure, and resilient.

Checklist:

* [ ] API routes are documented.
* [ ] Request validation is implemented.
* [ ] Response formats are consistent.
* [ ] HTTP status codes are appropriate.
* [ ] Authentication is enforced.
* [ ] Authorization is enforced.
* [ ] Pagination is implemented for large collections.
* [ ] Request payload limits are configured.
* [ ] Rate limiting is configured.
* [ ] Timeouts are defined.
* [ ] Error responses are standardized.
* [ ] API versioning strategy is defined where needed.
* [ ] Idempotency is supported for operations that require it.
* [ ] API documentation is available.
* [ ] Deprecated endpoints have a migration plan.

Example response:

```json
{
  "success": false,
  "message": "Resource not found",
  "error": {
    "code": "RESOURCE_NOT_FOUND"
  }
}
```

Do not expose internal exception messages, SQL statements, stack traces, or secrets in production API responses.

# 🗁 Error Handling

Production applications must handle unexpected failures without exposing sensitive information or leaving the system in an inconsistent state.

Checklist:

* [ ] Centralized error handling is implemented.
* [ ] Expected errors are handled appropriately.
* [ ] Unexpected errors are logged.
* [ ] Error responses do not reveal implementation details.
* [ ] Asynchronous failures are handled.
* [ ] Unhandled promise rejections are monitored.
* [ ] Uncaught exceptions have a controlled shutdown strategy.
* [ ] External dependency failures are handled.
* [ ] Database transaction failures are handled.
* [ ] Error identifiers or correlation IDs are included where useful.

Example:

```typescript
import type {
  NextFunction,
  Request,
  Response,
} from "express";

function errorHandler(
  error: Error,
  req: Request,
  res: Response,
  next: NextFunction,
) {
  console.error({
    message: error.message,
    path: req.path,
  });

  if (res.headersSent) {
    return next(error);
  }

  return res.status(500).json({
    success: false,
    message: "Internal server error",
  });
}
```

Production logging should use a structured logger with appropriate redaction rather than unrestricted console output.

# 🗁 Logging Readiness

Logs provide information about application events and failures.

Checklist:

* [ ] Structured logging is configured.
* [ ] Log levels are defined.
* [ ] Request IDs or correlation IDs are available.
* [ ] Important application events are logged.
* [ ] Authentication and authorization events are logged appropriately.
* [ ] Database errors are recorded.
* [ ] Background job failures are recorded.
* [ ] Sensitive information is redacted.
* [ ] Log retention is configured.
* [ ] Log rotation or centralized collection is configured.
* [ ] Production logs are accessible to authorized operators.
* [ ] Log storage capacity is monitored.

Recommended log levels:

| Level | Purpose |
| --- | --- |
| `fatal` | Application cannot continue safely |
| `error` | An operation failed |
| `warn` | Unexpected or potentially harmful condition |
| `info` | Important operational event |
| `debug` | Diagnostic information |
| `trace` | Very detailed execution information |

Production log verbosity should be selected according to operational requirements.

# 🗁 Monitoring and Observability

A production system must provide enough visibility to detect and investigate problems.

Checklist:

* [ ] Application metrics are collected.
* [ ] Request rate is monitored.
* [ ] Error rate is monitored.
* [ ] Response latency is monitored.
* [ ] CPU utilization is monitored.
* [ ] Memory usage is monitored.
* [ ] Event-loop delay is monitored where relevant.
* [ ] Database performance is monitored.
* [ ] Cache performance is monitored.
* [ ] Queue depth is monitored.
* [ ] External dependency health is monitored.
* [ ] Application logs are centralized.
* [ ] Distributed tracing is available where needed.
* [ ] Dashboards are configured.
* [ ] Alert notifications are tested.
* [ ] Monitoring-system health is monitored.

Recommended metrics:

```text
http_requests_total

http_request_duration_seconds

process_resident_memory_bytes

process_cpu_seconds_total

database_connections_active

queue_jobs_waiting

cache_hits_total

cache_misses_total
```

# 🗁 Alerting Readiness

Alerts should notify the responsible people when important service conditions require attention.

Checklist:

* [ ] Critical alerts are defined.
* [ ] Alert thresholds are based on meaningful conditions.
* [ ] Alerts have clear severity levels.
* [ ] Notification channels are configured.
* [ ] Alert ownership is defined.
* [ ] Alert delivery is tested.
* [ ] Duplicate notifications are controlled.
* [ ] Alert fatigue is reviewed.
* [ ] Runbooks are available for important alerts.
* [ ] Escalation procedures are documented.

Useful alert conditions:

* High HTTP 5xx error rate.
* Excessive request latency.
* Application unavailable.
* Database connection exhaustion.
* High memory consumption.
* Disk capacity approaching its limit.
* Background queue continuously growing.
* Backup jobs failing.
* Certificate expiration approaching.

# 🗁 Performance Readiness

Production performance should be measured under realistic conditions.

Checklist:

* [ ] Critical endpoints are benchmarked.
* [ ] Response latency is measured.
* [ ] p95 and p99 latency are monitored.
* [ ] Database queries are optimized.
* [ ] Necessary indexes exist.
* [ ] N+1 query problems are addressed.
* [ ] Connection pools are configured.
* [ ] Caching is used where appropriate.
* [ ] Cache invalidation is understood.
* [ ] Request payload limits are configured.
* [ ] CPU-intensive operations are reviewed.
* [ ] Memory consumption is monitored.
* [ ] Event-loop blocking is investigated.
* [ ] Load testing has been performed.
* [ ] Resource limits are understood.

Do not optimize based only on assumptions. Use profiling, metrics, and load-testing results to identify actual bottlenecks.

# 🗁 Scalability and Capacity

Production infrastructure should be able to handle expected demand.

Checklist:

* [ ] Expected traffic is estimated.
* [ ] Peak traffic is considered.
* [ ] Horizontal scaling strategy is defined.
* [ ] Vertical scaling limits are understood.
* [ ] Load balancing is configured where required.
* [ ] Application instances can operate independently.
* [ ] Shared session storage is considered.
* [ ] Cache architecture supports multiple instances.
* [ ] Database connection capacity is planned.
* [ ] Queue processing capacity is planned.
* [ ] Autoscaling behavior is tested where available.
* [ ] Capacity thresholds are monitored.

Example capacity calculation:

```text
Expected Peak Traffic: 1,000 requests/second

Measured Capacity per Instance:
250 requests/second

Theoretical Minimum:
1,000 / 250 = 4 instances
```

Actual production capacity must account for resource headroom, uneven traffic distribution, failure tolerance, and workload variation.

# 🗁 Caching Readiness

Caching can reduce database load and improve response times.

Checklist:

* [ ] Cache strategy is documented.
* [ ] TTL values are configured.
* [ ] Cache invalidation is implemented.
* [ ] Cache failures have a fallback strategy.
* [ ] Cache memory limits are configured.
* [ ] Cache eviction behavior is understood.
* [ ] Cache hit and miss rates are monitored.
* [ ] Sensitive information is not exposed through shared caches.
* [ ] Distributed cache consistency requirements are understood.
* [ ] Cache stampede protection is considered.

The application should remain correct when cached data expires or becomes unavailable.

# 🗁 Background Job Readiness

Background jobs perform work outside the normal HTTP request-response cycle.

Examples:

* Sending emails.
* Processing payments.
* Generating reports.
* Processing uploaded files.
* Synchronizing external systems.

Checklist:

* [ ] Workers run under process supervision.
* [ ] Job retries are configured.
* [ ] Retry limits are defined.
* [ ] Exponential backoff is considered.
* [ ] Failed jobs are recorded.
* [ ] Dead-letter handling is implemented where appropriate.
* [ ] Jobs are idempotent where necessary.
* [ ] Queue depth is monitored.
* [ ] Long-running jobs have suitable timeouts.
* [ ] Graceful worker shutdown is implemented.
* [ ] Duplicate execution is handled.
* [ ] Job payloads do not expose sensitive data.

# 🗁 Message Queue Readiness

For systems using RabbitMQ, Kafka, or other brokers:

* [ ] Broker availability is monitored.
* [ ] Producer error handling is implemented.
* [ ] Consumer failures are monitored.
* [ ] Message acknowledgment behavior is correct.
* [ ] Retry policies are defined.
* [ ] Dead-letter handling is configured.
* [ ] Consumer lag is monitored.
* [ ] Message retention is configured.
* [ ] Duplicate delivery is handled.
* [ ] Idempotent processing is implemented where required.
* [ ] Broker authentication and authorization are configured.

Do not assume that message delivery always happens exactly once. Design consumers to handle duplicate delivery and retries safely.

# 🗁 File Storage Readiness

Applications that upload or generate files need reliable storage.

Checklist:

* [ ] File storage strategy is defined.
* [ ] File size limits are configured.
* [ ] Allowed file types are validated.
* [ ] File names are handled safely.
* [ ] Storage access is restricted.
* [ ] Private files are not publicly accessible.
* [ ] File backups or durability requirements are defined.
* [ ] Object storage permissions are configured.
* [ ] Download authorization is enforced.
* [ ] Temporary files are cleaned up.
* [ ] Malware scanning is considered where appropriate.
* [ ] Storage capacity is monitored.

For scalable deployments, object storage is often preferable to storing persistent uploads inside application containers.

# 🗁 External Service Dependencies

Backend applications frequently depend on external APIs and services.

Examples:

* Payment gateways.
* Email providers.
* SMS services.
* OAuth providers.
* Cloud storage.
* Third-party APIs.

Checklist:

* [ ] External service credentials are configured.
* [ ] Connection timeouts are defined.
* [ ] Request timeouts are defined.
* [ ] Retry behavior is controlled.
* [ ] Exponential backoff is considered.
* [ ] Circuit breakers are considered for unstable dependencies.
* [ ] Rate limits are respected.
* [ ] External failures are logged.
* [ ] Dependency availability is monitored.
* [ ] Fallback behavior is defined where possible.
* [ ] Webhook signatures are verified.

A failure in an external dependency should not unnecessarily bring down unrelated application functionality.

# 🗁 Networking and DNS

Production networking should be predictable and secure.

Checklist:

* [ ] Production DNS records are correct.
* [ ] Domain ownership is verified.
* [ ] TLS certificates match the deployed domains.
* [ ] Firewall rules are restrictive.
* [ ] Required ports are open.
* [ ] Internal services are not unnecessarily exposed.
* [ ] Reverse proxy configuration is tested.
* [ ] Load balancer routing is verified.
* [ ] Network timeouts are configured.
* [ ] DNS expiration and renewal processes are understood.
* [ ] Network connectivity to dependencies is tested.

# 🗁 Deployment Readiness

Deployment processes should be repeatable and recoverable.

Checklist:

* [ ] Deployment steps are documented.
* [ ] CI/CD pipeline is configured.
* [ ] Automated tests run before release.
* [ ] Build artifacts are reproducible.
* [ ] Deployment artifacts are versioned.
* [ ] Secrets are injected securely.
* [ ] Database migrations are reviewed.
* [ ] Deployment strategy is defined.
* [ ] Health checks are configured.
* [ ] Graceful shutdown is implemented.
* [ ] Post-deployment smoke tests are available.
* [ ] Rollback procedures are documented.
* [ ] Previous release artifacts are available.
* [ ] Deployment permissions are restricted.
* [ ] Release history is maintained.

# 🗁 Health Checks

Health checks help infrastructure and operators understand application status.

Checklist:

* [ ] Liveness endpoint exists.
* [ ] Readiness endpoint exists.
* [ ] Startup checks are configured where needed.
* [ ] Health endpoints return appropriate status codes.
* [ ] Readiness reflects the ability to serve traffic.
* [ ] Liveness does not unnecessarily depend on external services.
* [ ] Health-check timeouts are configured.
* [ ] Health checks are tested during failures.
* [ ] Load balancers use the correct health endpoint.
* [ ] Orchestrator probes are configured appropriately.

Common endpoints:

```text
/health/live
/health/ready
/health/startup
```

The exact endpoint structure depends on the application and deployment platform.

# 🗁 Graceful Shutdown

Graceful shutdown allows an application to stop without unnecessarily interrupting active operations.

Checklist:

* [ ] SIGTERM is handled.
* [ ] New requests are no longer accepted.
* [ ] Existing requests are allowed to finish within a defined timeout.
* [ ] Background workers stop accepting new jobs.
* [ ] Active jobs are completed or safely released.
* [ ] Database connections are closed.
* [ ] Redis connections are closed.
* [ ] Message broker connections are closed.
* [ ] Shutdown timeouts are configured.
* [ ] Forced termination is handled as a final fallback.

A production application should not depend on immediate process termination as its normal shutdown mechanism.

# 🗁 Availability and Reliability

Reliability means the system continues to provide its intended functionality despite failures.

Checklist:

* [ ] Service availability objective is defined.
* [ ] Critical dependencies have failure strategies.
* [ ] Single points of failure are identified.
* [ ] Redundancy is implemented where justified.
* [ ] Load balancing is configured where needed.
* [ ] Recovery procedures are documented.
* [ ] Failure scenarios are tested.
* [ ] Incident response procedures exist.
* [ ] Error budgets are tracked where SLOs are used.
* [ ] Critical operations have suitable timeouts and retries.

Reliability targets should reflect actual business requirements rather than arbitrary percentages.

# 🗁 Data Protection and Privacy

Production systems frequently process sensitive user information.

Checklist:

* [ ] Sensitive data collection is minimized.
* [ ] Data access is restricted.
* [ ] Sensitive data is encrypted where appropriate.
* [ ] Data retention policies are defined.
* [ ] Personal information is protected in logs.
* [ ] Data deletion requirements are supported.
* [ ] Data export requirements are understood.
* [ ] Backup access is restricted.
* [ ] Data handling requirements are documented.
* [ ] Applicable privacy and regulatory obligations are reviewed.

# 🗁 Infrastructure Security

Production infrastructure must be protected against unauthorized access.

Checklist:

* [ ] Administrative access is restricted.
* [ ] SSH authentication is secure.
* [ ] Unnecessary services are disabled.
* [ ] Firewall rules are reviewed.
* [ ] Operating system updates are maintained.
* [ ] Container images are scanned.
* [ ] Containers run with appropriate privileges.
* [ ] Network segmentation is considered.
* [ ] Administrative actions are audited.
* [ ] Infrastructure credentials are rotated.
* [ ] Backup systems are protected.

# 🗁 Dependency and Supply Chain Security

Third-party dependencies can introduce vulnerabilities into production applications.

Checklist:

* [ ] Dependencies are reviewed.
* [ ] Lockfiles are committed.
* [ ] Vulnerability scanning is performed.
* [ ] Unmaintained packages are evaluated.
* [ ] Unnecessary dependencies are removed.
* [ ] Package sources are trusted.
* [ ] Build artifacts are traceable.
* [ ] Container images are scanned.
* [ ] Dependency update procedures are defined.
* [ ] Critical vulnerabilities have a remediation process.

Useful commands:

```bash
npm audit
```

```bash
npm outdated
```

These commands provide useful dependency information but do not replace a complete security review.

# 🗁 Testing Readiness

Testing should cover application behavior before and after deployment.

Checklist:

* [ ] Unit tests pass.
* [ ] Integration tests pass.
* [ ] API tests pass.
* [ ] End-to-end tests cover critical workflows.
* [ ] Authentication tests pass.
* [ ] Authorization tests pass.
* [ ] Database migration tests pass.
* [ ] Error handling tests pass.
* [ ] Load testing is performed where appropriate.
* [ ] Security testing is performed.
* [ ] Smoke tests run after deployment.
* [ ] Critical regression tests are maintained.

Test coverage is useful as a measurement, but high coverage alone does not guarantee correctness.

# 🗁 Incident Response Readiness

A production incident is an event that disrupts or degrades normal service operation.

Checklist:

* [ ] Incident response process is documented.
* [ ] Incident severity levels are defined.
* [ ] Responsible teams are identified.
* [ ] Escalation procedures are documented.
* [ ] On-call responsibilities are assigned where needed.
* [ ] Monitoring alerts reach the correct people.
* [ ] Diagnostic dashboards are available.
* [ ] Runbooks exist for common failures.
* [ ] Rollback procedures are available.
* [ ] Communication procedures are defined.
* [ ] Incident records are maintained.
* [ ] Post-incident reviews are performed.

A useful incident workflow:

```text
Incident Detected
       │
       ▼
Assess Severity
       │
       ▼
Assign Responsibility
       │
       ▼
Investigate
       │
       ▼
Mitigate Impact
       │
       ▼
Restore Service
       │
       ▼
Verify Recovery
       │
       ▼
Post-Incident Review
```

# 🗁 Operational Documentation

Production systems need documentation that helps developers and operators understand how to maintain them.

Checklist:

* [ ] Architecture documentation exists.
* [ ] Environment configuration is documented.
* [ ] Deployment instructions are documented.
* [ ] Rollback instructions are documented.
* [ ] Database migration procedures are documented.
* [ ] Backup and restore procedures are documented.
* [ ] Monitoring dashboards are documented.
* [ ] Alert response procedures are documented.
* [ ] External dependencies are documented.
* [ ] Important operational commands are documented.
* [ ] Ownership and escalation information is available.

Documentation should be updated whenever important operational behavior changes.

# 🗁 Cost and Resource Management

Production readiness also includes financial and capacity considerations.

Checklist:

* [ ] Infrastructure costs are estimated.
* [ ] Database costs are understood.
* [ ] Storage costs are monitored.
* [ ] Network transfer costs are considered.
* [ ] Logging retention costs are reviewed.
* [ ] Monitoring platform costs are reviewed.
* [ ] Autoscaling limits are configured.
* [ ] Unused resources are identified.
* [ ] Resource utilization is reviewed regularly.
* [ ] Budget alerts are configured where available.

An application that works correctly but consumes uncontrolled resources is not operationally sustainable.

# 🗁 Final Production Readiness Checklist

Use this consolidated checklist before releasing a backend application.

**Application**

* [ ] Production build succeeds.
* [ ] Application starts correctly.
* [ ] Required configuration is validated.
* [ ] Error handling is implemented.
* [ ] Graceful shutdown is implemented.
* [ ] Health endpoints work.

**Security**

* [ ] Authentication is secure.
* [ ] Authorization is enforced.
* [ ] Inputs are validated.
* [ ] HTTPS is enabled.
* [ ] Secrets are protected.
* [ ] Dependencies are reviewed.
* [ ] Sensitive data is protected.

**Database and Storage**

* [ ] Database is accessible.
* [ ] Migrations are tested.
* [ ] Connection pooling is configured.
* [ ] Backups are automated.
* [ ] Restore procedures are tested.
* [ ] File storage is secured.

**Performance and Reliability**

* [ ] Critical endpoints are tested.
* [ ] Database queries are reviewed.
* [ ] Caching is configured where appropriate.
* [ ] Timeouts and retries are defined.
* [ ] Load testing is completed where required.
* [ ] Capacity limits are understood.

**Monitoring**

* [ ] Metrics are collected.
* [ ] Logs are centralized.
* [ ] Alerts are configured.
* [ ] Dashboards are available.
* [ ] Critical dependencies are monitored.
* [ ] Alert delivery is tested.

**Deployment**

* [ ] CI/CD pipeline works.
* [ ] Deployment procedure is documented.
* [ ] Database migrations are coordinated.
* [ ] Smoke tests are available.
* [ ] Rollback is documented and tested.
* [ ] Release version is recorded.

**Operations**

* [ ] Incident response process exists.
* [ ] Runbooks are available.
* [ ] Backup recovery is understood.
* [ ] Administrative access is restricted.
* [ ] Operational ownership is assigned.
* [ ] Cost and resource limits are reviewed.

# 🗁 Production Readiness Review

Before launch, perform a formal review with the responsible engineering and operations teams.

A useful review should answer:

**Application**

* Does the application behave correctly under expected conditions?
* Can failures be handled safely?
* Are critical workflows tested?

**Security**

* Can unauthorized users access protected resources?
* Are secrets and sensitive data protected?
* Are dependencies and infrastructure reviewed?

**Reliability**

* What happens when the database becomes unavailable?
* What happens when an external service times out?
* Can the application recover after a process restart?

**Performance**

* Can the application handle expected peak traffic?
* Are slow operations identifiable?
* Are resource limits understood?

**Operations**

* Can the team detect failures?
* Can the team investigate incidents?
* Can the previous version be restored?
* Are recovery responsibilities clear?

A production release should proceed only when the risks are understood and the required controls are in place.

# 🗁 Practical Exercises

**Exercise: Audit an Existing Backend**

Choose an existing Node.js application.

Evaluate its configuration, security, database, logging, monitoring, and deployment readiness.

**Exercise: Create a Production Readiness Document**

Create a Markdown checklist containing all critical production requirements for your application.

Mark each requirement as:

* Not Started.
* In Progress.
* Completed.
* Not Applicable.

**Exercise: Review Application Security**

Test authentication, authorization, input validation, rate limiting, and secret handling.

Document any weaknesses.

**Exercise: Review Database Recovery**

Create a database backup.

Restore it in a separate environment and verify that the data is usable.

**Exercise: Simulate an Infrastructure Failure**

Stop a database or Redis instance.

Observe how the backend responds and whether the application recovers correctly.

**Exercise: Review Monitoring**

Create a dashboard showing request rate, error rate, response latency, memory usage, and database connections.

Configure alerts for important failure conditions.

**Exercise: Test Deployment Recovery**

Deploy a new application version.

Introduce a controlled failure and execute the documented rollback procedure.

**Exercise: Conduct a Production Readiness Review**

Ask another developer to review your checklist.

Identify missing requirements and prioritize unresolved risks.

# 🗁 Key Takeaways

* Production readiness involves more than deploying application code.
* Configuration must be validated and secrets must be protected.
* Security must cover authentication, authorization, input validation, and infrastructure.
* Database migrations and backup recovery require explicit planning.
* APIs should have consistent error handling, validation, and access controls.
* Logging, metrics, tracing, and alerting provide operational visibility.
* Performance and scalability should be validated under realistic workloads.
* Background workers and message queues need independent reliability controls.
* Graceful shutdown and health checks support safer deployments.
* Rollback and incident response procedures are essential.
* Documentation helps teams maintain production systems.
* A production readiness review reduces operational risk before launch.

# 🗁 Further Reading

* [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
* [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)
* [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
* [OWASP Top 10](https://owasp.org/www-project-top-ten/)
* [Node.js Documentation](https://nodejs.org/docs/latest/api/)
* [Docker Documentation](https://docs.docker.com/)
* [Kubernetes Documentation](https://kubernetes.io/docs/home/)
* [Prometheus Documentation](https://prometheus.io/docs/)
* [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
* [The Twelve-Factor App](https://12factor.net/)
* [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
