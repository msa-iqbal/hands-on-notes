# Express.js Production Checklist

A production-ready Express.js application requires more than working routes and successful API responses.

It must be secure, reliable, maintainable, observable, scalable, and prepared to handle unexpected failures.

This checklist brings together the essential practices for preparing an Express.js application for production deployment.

Use it when developing a new backend, reviewing an existing application, or preparing a release.

# 🗁 Production Readiness Fundamentals

A production-ready Express.js application should address the following areas:

* Application configuration.
* Security.
* Request validation.
* Error handling.
* Logging.
* Database management.
* Performance.
* Rate limiting.
* Health checks.
* Graceful shutdown.
* Testing.
* Deployment.
* Monitoring.
* Backup and recovery.

Production readiness is not a single configuration setting. It is the result of several engineering practices working together.

# 🗁 Project Structure

Keep the application organized and maintainable.

Recommended structure:

```text
src/
├── config/
│   ├── database.js
│   └── env.js
├── controllers/
├── middleware/
├── routes/
├── services/
├── repositories/
├── validators/
├── utils/
├── errors/
├── app.js
└── server.js

tests/
├── unit/
├── integration/
└── e2e/

.env
.env.example
.gitignore
package.json
```

Checklist:

* [ ] Separate application configuration from business logic.
* [ ] Keep route handlers focused on HTTP concerns.
* [ ] Move business logic into service modules.
* [ ] Use repositories or dedicated data-access modules where appropriate.
* [ ] Keep middleware reusable.
* [ ] Centralize error-handling logic.
* [ ] Separate application initialization from server startup.
* [ ] Keep test files organized.
* [ ] Avoid unnecessary circular dependencies.
* [ ] Use consistent naming conventions.

# 🗁 Environment Configuration

Production applications should use environment-specific configuration.

Common environment variables include:

```env
NODE_ENV=production
PORT=3000

DATABASE_URL=your-database-connection-string

REDIS_URL=your-redis-connection-string

JWT_ACCESS_SECRET=your-access-token-secret
JWT_REFRESH_SECRET=your-refresh-token-secret

LOG_LEVEL=info
```

Checklist:

* [ ] Use environment variables for deployment-specific settings.
* [ ] Never hardcode passwords, tokens, or private keys.
* [ ] Never commit `.env` files containing secrets.
* [ ] Maintain a `.env.example` file.
* [ ] Validate required environment variables during startup.
* [ ] Use secure secret-management systems in production.
* [ ] Keep development, testing, and production configurations separate.
* [ ] Avoid exposing internal configuration through API responses.
* [ ] Set `NODE_ENV=production` in production environments.
* [ ] Rotate credentials when necessary.

# 🗁 Security

Security should be considered throughout the application lifecycle.

**HTTP security**

Use Helmet to configure commonly needed HTTP security headers.

```javascript
import helmet from "helmet";

app.use(helmet());
```

**CORS**

Configure allowed origins rather than allowing every origin by default.

```javascript
import cors from "cors";

app.use(
  cors({
    origin: [
      "https://example.com",
      "https://app.example.com",
    ],
    methods: ["GET", "POST", "PUT", "PATCH", "DELETE"],
    credentials: true,
  })
);
```

**Input validation**

Validate all untrusted input.

```javascript
import { z } from "zod";

const userSchema = z.object({
  name: z.string().min(2).max(100),
  email: z.string().email(),
});

app.post("/users", (req, res) => {
  const result = userSchema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).json({
      message: "Validation failed",
      errors: result.error.issues,
    });
  }

  res.status(201).json({
    message: "User data is valid",
    data: result.data,
  });
});
```

**Additional security practices**

* [ ] Use HTTPS in production.
* [ ] Configure Helmet.
* [ ] Configure CORS with explicit allowed origins.
* [ ] Validate request bodies, parameters, and query strings.
* [ ] Sanitize data where appropriate for its destination.
* [ ] Use parameterized database queries.
* [ ] Hash passwords with Argon2id or bcrypt.
* [ ] Never store plaintext passwords.
* [ ] Use secure session configuration.
* [ ] Protect cookie-based authentication against CSRF.
* [ ] Configure secure cookie attributes.
* [ ] Implement authentication and authorization.
* [ ] Apply rate limiting to sensitive endpoints.
* [ ] Limit request body sizes.
* [ ] Avoid exposing stack traces or internal errors.
* [ ] Keep dependencies updated.
* [ ] Audit dependencies for known vulnerabilities.
* [ ] Restrict file uploads by size, type, and content.
* [ ] Avoid logging passwords, tokens, and sensitive personal information.

# 🗁 Authentication and Authorization

Authentication verifies who a user is.

Authorization determines what an authenticated user is allowed to do.

Checklist:

* [ ] Use a well-defined authentication strategy.
* [ ] Hash passwords securely.
* [ ] Validate access tokens and their expiration.
* [ ] Protect refresh tokens.
* [ ] Implement role-based or permission-based authorization where required.
* [ ] Verify resource ownership when accessing user-specific data.
* [ ] Apply authentication middleware to protected routes.
* [ ] Avoid trusting user roles supplied directly in request bodies.
* [ ] Implement secure password-reset workflows.
* [ ] Revoke or rotate credentials when appropriate.

Example authorization middleware:

```javascript
function authorize(...allowedRoles) {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({
        message: "Authentication required",
      });
    }

    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({
        message: "Access denied",
      });
    }

    next();
  };
}
```

Use this middleware after authentication middleware has populated `req.user`.

# 🗁 Request Validation and Error Handling

Invalid requests and unexpected failures must be handled consistently.

Checklist:

* [ ] Validate all external input.
* [ ] Use a schema-validation library where appropriate.
* [ ] Return consistent validation errors.
* [ ] Use meaningful HTTP status codes.
* [ ] Implement centralized error-handling middleware.
* [ ] Handle asynchronous errors correctly.
* [ ] Distinguish operational errors from programming errors.
* [ ] Avoid exposing internal implementation details.
* [ ] Log unexpected server errors.
* [ ] Handle database and external-service failures.
* [ ] Ensure rejected Promises reach error-handling middleware.

Example centralized error handler:

```javascript
function errorHandler(err, req, res, next) {
  console.error(err);

  if (res.headersSent) {
    return next(err);
  }

  const statusCode = err.statusCode || 500;

  res.status(statusCode).json({
    success: false,
    message:
      statusCode === 500
        ? "Internal server error"
        : err.message,
  });
}

app.use(errorHandler);
```

In production, use a structured logger rather than relying on `console.error`.

# 🗁 Logging

Logging provides visibility into application behavior.

A structured logging library such as Pino or Winston is useful for production applications.

Example using Pino:

```javascript
import pino from "pino";

const logger = pino({
  level: process.env.LOG_LEVEL || "info",
});

logger.info("Application started");

logger.error(
  { error: new Error("Database unavailable") },
  "Database connection failed"
);
```

Checklist:

* [ ] Use a structured logging library.
* [ ] Configure log levels.
* [ ] Include timestamps.
* [ ] Include request IDs or correlation IDs.
* [ ] Log application startup and shutdown.
* [ ] Log unexpected errors.
* [ ] Record important security events.
* [ ] Avoid logging passwords and access tokens.
* [ ] Avoid logging unnecessary sensitive data.
* [ ] Use centralized log collection where appropriate.
* [ ] Configure log retention and rotation.
* [ ] Ensure logs are useful for debugging production incidents.

# 🗁 Database Management

Database reliability directly affects application reliability.

Checklist:

* [ ] Use a connection pool.
* [ ] Configure connection limits.
* [ ] Configure connection timeouts.
* [ ] Use parameterized queries.
* [ ] Use transactions for operations that require atomicity.
* [ ] Create indexes for important query patterns.
* [ ] Monitor slow queries.
* [ ] Avoid unnecessary database queries.
* [ ] Implement migrations.
* [ ] Back up important data.
* [ ] Test database restoration.
* [ ] Handle connection failures.
* [ ] Close database connections during graceful shutdown.
* [ ] Avoid exposing database credentials.

Example PostgreSQL pool configuration:

```javascript
import pg from "pg";

const { Pool } = pg;

export const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 20,
  idleTimeoutMillis: 30_000,
  connectionTimeoutMillis: 5_000,
});
```

Pool values should be adjusted according to application workload and database capacity.

# 🗁 Rate Limiting

Rate limiting restricts how frequently clients can access an API.

It helps protect against:

* Brute-force attacks.
* Excessive requests.
* Accidental request loops.
* Resource exhaustion.
* Certain forms of application abuse.

Example using `express-rate-limit`:

```javascript
import rateLimit from "express-rate-limit";

const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 100,
  standardHeaders: "draft-8",
  legacyHeaders: false,
  message: {
    message: "Too many requests",
  },
});

app.use("/api", apiLimiter);
```

Checklist:

* [ ] Apply rate limiting to public APIs.
* [ ] Use stricter limits for authentication endpoints.
* [ ] Consider per-user or per-API-key limits.
* [ ] Use a shared store when running multiple application instances.
* [ ] Configure trusted proxy settings correctly.
* [ ] Return HTTP `429 Too Many Requests` when limits are exceeded.
* [ ] Monitor rate-limit events.

A shared store, such as Redis, is important when multiple instances must enforce consistent rate limits.

# 🗁 Performance Optimization

Production applications should be designed to handle their expected workload.

Checklist:

* [ ] Avoid blocking the Node.js event loop.
* [ ] Avoid expensive synchronous operations in request handlers.
* [ ] Use asynchronous I/O where appropriate.
* [ ] Optimize database queries.
* [ ] Add indexes for frequently queried fields.
* [ ] Use caching for suitable data.
* [ ] Configure pagination for large collections.
* [ ] Avoid returning unnecessarily large responses.
* [ ] Compress responses when beneficial.
* [ ] Use streams for large files.
* [ ] Set appropriate request and connection timeouts.
* [ ] Profile CPU and memory usage.
* [ ] Run load tests.
* [ ] Monitor latency and throughput.

Example response compression:

```javascript
import compression from "compression";

app.use(compression());
```

Compression can reduce response sizes, although its CPU cost and value depend on the workload and deployment environment.

# 🗁 Caching

Caching can reduce repeated computation and database load.

Common caching options include:

* In-memory caching.
* Redis.
* CDN caching.
* HTTP caching headers.
* Database query caching.

Checklist:

* [ ] Identify suitable data for caching.
* [ ] Choose an appropriate cache strategy.
* [ ] Configure cache expiration.
* [ ] Define cache invalidation rules.
* [ ] Avoid caching sensitive responses unintentionally.
* [ ] Monitor cache hit and miss rates.
* [ ] Handle cache failures gracefully.
* [ ] Avoid treating cached data as permanently authoritative.

Example HTTP caching:

```javascript
app.get("/public/config", (req, res) => {
  res.set("Cache-Control", "public, max-age=300");

  res.json({
    featureEnabled: true,
  });
});
```

Only use public caching when the response is genuinely safe to share across clients.

# 🗁 Health Checks

Health checks allow deployment platforms and monitoring systems to evaluate application availability.

A typical application exposes readiness and liveness endpoints.

```javascript
let isShuttingDown = false;

app.get("/health/live", (req, res) => {
  res.status(200).json({
    status: "alive",
  });
});

app.get("/health/ready", (req, res) => {
  if (isShuttingDown) {
    return res.status(503).json({
      status: "not-ready",
    });
  }

  res.status(200).json({
    status: "ready",
  });
});
```

Checklist:

* [ ] Implement a liveness endpoint.
* [ ] Implement a readiness endpoint.
* [ ] Return appropriate HTTP status codes.
* [ ] Keep health endpoints lightweight.
* [ ] Avoid exposing secrets or internal infrastructure details.
* [ ] Ensure readiness reflects the application's ability to accept traffic.
* [ ] Configure deployment-platform health probes.
* [ ] Test health checks during startup and shutdown.

# 🗁 Graceful Shutdown

Production applications should terminate safely.

Checklist:

* [ ] Handle `SIGTERM`.
* [ ] Handle `SIGINT`.
* [ ] Prevent duplicate shutdown execution.
* [ ] Mark the application as not ready.
* [ ] Stop accepting new HTTP connections.
* [ ] Allow active requests to finish.
* [ ] Configure a shutdown deadline.
* [ ] Close database connections.
* [ ] Close Redis connections.
* [ ] Stop message queue consumers.
* [ ] Stop background workers.
* [ ] Close WebSocket connections.
* [ ] Flush logs and telemetry.
* [ ] Exit with an appropriate process status code.
* [ ] Coordinate shutdown timeouts with Docker or Kubernetes.

# 🗁 Testing

Testing helps identify problems before they reach production.

A comprehensive testing strategy should include:

**Unit tests**

Test individual functions, services, and modules.

**Integration tests**

Test interactions between application components and external dependencies.

**API tests**

Verify HTTP endpoints, request validation, authentication, and response behavior.

**End-to-end tests**

Test complete user workflows through the application.

**Load tests**

Evaluate performance under expected and peak traffic.

Checklist:

* [ ] Write unit tests for important business logic.
* [ ] Test API endpoints.
* [ ] Test validation failures.
* [ ] Test authentication and authorization.
* [ ] Test error-handling behavior.
* [ ] Test database interactions.
* [ ] Test rate limiting.
* [ ] Test graceful shutdown.
* [ ] Test important integration workflows.
* [ ] Run tests automatically in CI.
* [ ] Test production builds.
* [ ] Test application behavior under load.

# 🗁 Dependency Management

Outdated or vulnerable dependencies can introduce security and reliability problems.

Checklist:

* [ ] Keep dependencies updated.
* [ ] Review dependency changes before upgrading.
* [ ] Remove unused dependencies.
* [ ] Commit the package lock file.
* [ ] Use reproducible dependency installation.
* [ ] Audit known vulnerabilities.
* [ ] Avoid installing untrusted packages.
* [ ] Review dependency licenses when required.
* [ ] Pin or constrain versions according to project policy.

Useful commands:

```bash
npm install

npm ci

npm outdated

npm audit

npm audit fix
```

`npm ci` installs dependencies from the lock file and is particularly useful in automated build environments.

Review audit findings before applying fixes, especially when changes may introduce breaking updates.

# 🗁 Deployment

A reliable deployment process reduces downtime and release-related failures.

Checklist:

* [ ] Build the application before deployment.
* [ ] Install production dependencies correctly.
* [ ] Configure environment variables.
* [ ] Configure reverse proxy settings.
* [ ] Configure HTTPS.
* [ ] Configure health checks.
* [ ] Use a process manager or container orchestrator.
* [ ] Implement graceful shutdown.
* [ ] Use a controlled deployment strategy.
* [ ] Verify database migration compatibility.
* [ ] Maintain a rollback strategy.
* [ ] Test the deployment process.
* [ ] Avoid exposing internal application ports unnecessarily.

Common deployment strategies include:

* Rolling deployment.
* Blue-green deployment.
* Canary deployment.

Choose a strategy based on infrastructure, traffic requirements, and acceptable deployment risk.

# 🗁 Monitoring and Observability

Monitoring helps identify application failures and performance degradation.

Important metrics include:

| Metric | Purpose |
| --- | --- |
| Request rate | Measures incoming traffic |
| Error rate | Measures failed requests |
| Latency | Measures response time |
| Throughput | Measures processed work |
| CPU usage | Identifies CPU pressure |
| Memory usage | Identifies memory pressure |
| Database connections | Tracks pool utilization |
| Event loop delay | Identifies event loop congestion |
| Queue depth | Tracks background processing backlog |

Checklist:

* [ ] Collect application logs.
* [ ] Monitor request rates.
* [ ] Monitor response latency.
* [ ] Track error rates.
* [ ] Monitor CPU and memory.
* [ ] Monitor database health.
* [ ] Monitor cache performance.
* [ ] Monitor background job queues.
* [ ] Configure alerts for important failures.
* [ ] Use distributed tracing when appropriate.
* [ ] Track request IDs across services.
* [ ] Define operational dashboards.

# 🗁 Backup and Recovery

Production systems should be prepared for data loss and infrastructure failure.

Checklist:

* [ ] Schedule database backups.
* [ ] Store backups securely.
* [ ] Restrict backup access.
* [ ] Define backup retention policies.
* [ ] Test backup restoration.
* [ ] Define recovery objectives.
* [ ] Document recovery procedures.
* [ ] Back up important application configuration.
* [ ] Verify that backups are usable.
* [ ] Test disaster-recovery procedures periodically.

Two useful concepts:

**Recovery Point Objective (RPO)**

The maximum acceptable amount of data loss measured in time.

**Recovery Time Objective (RTO)**

The target time required to restore a service after a failure.

# 🗁 Production Deployment Verification

Before releasing a new version, verify the application in its target environment.

Checklist:

* [ ] Application starts successfully.
* [ ] Required environment variables are present.
* [ ] Database connection succeeds.
* [ ] Database migrations complete.
* [ ] Health endpoints return expected responses.
* [ ] Authentication works.
* [ ] Authorization rules work.
* [ ] Critical API endpoints work.
* [ ] Validation errors are handled correctly.
* [ ] Logs are generated correctly.
* [ ] External integrations are reachable.
* [ ] Rate limiting works.
* [ ] HTTPS is configured.
* [ ] Monitoring receives application data.
* [ ] Graceful shutdown works.
* [ ] Rollback procedure is available.

# 🗁 Example Production Middleware Setup

The following example demonstrates a reasonable starting order for common Express middleware.

```javascript
import express from "express";
import helmet from "helmet";
import cors from "cors";
import compression from "compression";
import rateLimit from "express-rate-limit";

const app = express();

app.disable("x-powered-by");

app.use(helmet());

app.use(
  cors({
    origin: ["https://example.com"],
  })
);

app.use(compression());

app.use(
  express.json({
    limit: "1mb",
  })
);

app.use(
  express.urlencoded({
    extended: true,
    limit: "1mb",
  })
);

const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 100,
  standardHeaders: "draft-8",
  legacyHeaders: false,
});

app.use("/api", apiLimiter);

// Register application routes here.

// Register 404 middleware here.

// Register centralized error middleware last.
```

Middleware ordering matters.

For example:

* Security headers should be applied early.
* Body parsers must run before handlers that read parsed request bodies.
* Rate limiting should run before expensive route processing.
* Application routes should be registered before the final 404 handler.
* Error-handling middleware should be registered after routes and other middleware.

This is a starting point, not a complete production server. Authentication, validation, logging, health checks, and graceful shutdown should also be configured.

# 🗁 Final Production Checklist

Use this condensed checklist before every production release.

**Application**

* [ ] Organized project structure.
* [ ] Validated environment configuration.
* [ ] Appropriate error handling.
* [ ] Consistent API responses.

**Security**

* [ ] HTTPS enabled.
* [ ] Helmet configured.
* [ ] CORS restricted.
* [ ] Authentication and authorization tested.
* [ ] Input validation enabled.
* [ ] Rate limiting configured.
* [ ] Secrets protected.
* [ ] Dependencies audited.

**Data**

* [ ] Database connection pooling configured.
* [ ] Queries optimized.
* [ ] Transactions used where necessary.
* [ ] Migrations reviewed.
* [ ] Backups verified.

**Reliability**

* [ ] Health checks implemented.
* [ ] Graceful shutdown implemented.
* [ ] Background workers managed.
* [ ] External service failures handled.
* [ ] Deployment rollback available.

**Performance**

* [ ] No unnecessary blocking operations.
* [ ] Caching configured where appropriate.
* [ ] Pagination implemented.
* [ ] Load testing completed.
* [ ] Resource usage monitored.

**Operations**

* [ ] Structured logging enabled.
* [ ] Monitoring configured.
* [ ] Alerts configured.
* [ ] Deployment verified.
* [ ] Recovery procedures documented.

# 🗁 Key Takeaways

* Production readiness requires coordinated attention to security, reliability, performance, and operations.
* Environment variables and secret management protect application configuration.
* Input validation, authentication, authorization, and rate limiting protect API endpoints.
* Centralized error handling and structured logging improve maintainability and debugging.
* Database pooling, caching, and query optimization improve performance.
* Health checks help infrastructure manage application availability.
* Graceful shutdown prevents unnecessary interruption during deployments and restarts.
* Automated testing and deployment verification reduce release risk.
* Monitoring, backups, and recovery procedures prepare applications for operational failures.

A production-ready Express.js application is not simply one that works under normal conditions. It is one that can handle failures, protect data, recover from problems, and remain maintainable as the system grows.
