# Deployment Configuration

Deployment configuration defines the settings, parameters, credentials, and runtime behavior required to execute an application in a particular environment.

An application may use the same application code in development, staging, and production while requiring different configuration values in each environment.

Effective configuration management separates application behavior from environment-specific settings, improves deployment consistency, and reduces operational errors.

# 🗁 Understanding Deployment Configuration

### 🖆 What Is Deployment Configuration?

Deployment configuration describes how an application should run after it has been deployed.

It can include:

* Application environment.
* Server port.
* Database connection.
* API endpoints.
* Authentication settings.
* Logging configuration.
* Cache configuration.
* Feature flags.
* Resource limits.
* Network settings.
* TLS configuration.
* External service credentials.

Example:

```env
NODE_ENV=production
PORT=3000
LOG_LEVEL=info
DATABASE_HOST=db.example.internal
DATABASE_PORT=5432
```

The application reads these values at runtime rather than embedding them directly into its source code.

### 🖆 Why Configuration Management Matters

Proper configuration management helps teams:

* Deploy the same artifact to multiple environments.
* Avoid hardcoded environment-specific values.
* Protect sensitive credentials.
* Reduce configuration drift.
* Standardize deployment procedures.
* Support automated deployment.
* Simplify troubleshooting.
* Improve application portability.

### 🖆 Configuration vs Application Code

Application code defines what the application does.

Configuration defines how the application behaves in a particular environment.

| Application Code | Configuration |
|---|---|
| Business logic | API endpoint |
| Request handlers | Server port |
| Database queries | Database connection |
| Authentication implementation | Authentication provider settings |
| Logging implementation | Log level |
| Application features | Feature flag values |

Separating these concerns makes applications easier to maintain and deploy.

# 🗁 Types of Deployment Configuration

### 🖆 Environment Variables

Environment variables are key-value pairs provided to a running process.

Example:

```bash
export NODE_ENV=production
export PORT=3000
```

Read them in Node.js:

```javascript
const environment = process.env.NODE_ENV;
const port = process.env.PORT || 3000;

console.log(`Environment: ${environment}`);
console.log(`Port: ${port}`);
```

Run an application with inline variables:

```bash
NODE_ENV=production PORT=3000 node server.js
```

Environment variables are commonly used for:

* Application mode.
* Database connections.
* API endpoints.
* Feature flags.
* Runtime configuration.

They are convenient, but sensitive values still require appropriate protection.

### 🖆 Configuration Files

Configuration files store application settings in structured formats.

Common formats include:

* JSON.
* YAML.
* TOML.
* INI.
* XML.
* Properties files.

Example JSON:

```json
{
  "server": {
    "host": "0.0.0.0",
    "port": 3000
  },
  "logging": {
    "level": "info"
  }
}
```

Example YAML:

```yaml
server:
  host: 0.0.0.0
  port: 3000

logging:
  level: info
```

Configuration files are useful when applications have many related settings.

### 🖆 Command-Line Arguments

Applications can receive configuration through command-line arguments.

Example:

```bash
node server.js --port 3000 --environment production
```

A command-line argument can override a default setting or provide a deployment-specific value.

### 🖆 Runtime Configuration

Runtime configuration is supplied when the application starts or while it is running.

Examples include:

* Environment variables.
* Mounted configuration files.
* Container runtime parameters.
* Kubernetes ConfigMaps.
* Secret manager integrations.

Runtime configuration allows the same artifact to operate differently across environments.

### 🖆 Infrastructure Configuration

Infrastructure configuration defines the resources and platform settings required by an application.

Examples:

* Virtual machine size.
* Container resource limits.
* Network rules.
* Storage capacity.
* Load balancer settings.
* DNS records.
* Kubernetes deployment specifications.

Infrastructure configuration is commonly managed through Infrastructure as Code.

# 🗁 Configuration Hierarchy

### 🖆 Configuration Sources

Applications may receive settings from multiple sources.

A typical configuration hierarchy is:

```text
Application Defaults
       │
       ▼
Configuration Files
       │
       ▼
Environment Variables
       │
       ▼
Command-Line Arguments
       │
       ▼
Runtime Overrides
```

The exact precedence depends on the application or configuration framework.

A common precedence model is:

1. Default application values.
2. Configuration file values.
3. Environment variables.
4. Command-line arguments.

Higher-priority sources override lower-priority sources.

### 🖆 Example Configuration Precedence

Suppose an application has these values:

Default:

```javascript
const config = {
  port: 3000
};
```

Configuration file:

```json
{
  "port": 4000
}
```

Environment variable:

```bash
PORT=5000
```

The final port may become `5000` if environment variables have higher precedence than the configuration file.

Always define precedence explicitly to avoid unexpected behavior.

# 🗁 Environment-Specific Configuration

### 🖆 Development Configuration

Development configuration supports local development and debugging.

Example:

```env
NODE_ENV=development
PORT=3000
LOG_LEVEL=debug
DATABASE_HOST=localhost
DATABASE_NAME=app_development
```

Typical characteristics:

* Detailed error messages.
* Debug logging.
* Local services.
* Development database.
* Mock integrations.
* Relaxed debugging settings.

### 🖆 Staging Configuration

Staging configuration should closely resemble production.

Example:

```env
NODE_ENV=production
PORT=3000
LOG_LEVEL=info
DATABASE_HOST=staging-db.internal
DATABASE_NAME=app_staging
```

Typical characteristics:

* Production-like runtime.
* Staging database.
* Test credentials.
* Restricted debugging.
* Deployment validation.
* Monitoring integration.

### 🖆 Production Configuration

Production configuration is designed for real application workloads.

Example:

```env
NODE_ENV=production
PORT=3000
LOG_LEVEL=warn
DATABASE_HOST=production-db.internal
DATABASE_NAME=app_production
```

Typical characteristics:

* Production service endpoints.
* Secure credentials.
* Restricted access.
* Appropriate resource limits.
* Centralized logging.
* Monitoring and alerting.
* Performance-oriented settings.

Production settings should be managed through controlled configuration and secrets management systems.

### 🖆 Configuration Comparison

| Setting | Development | Staging | Production |
|---|---|---|---|
| Debugging | Enabled | Restricted | Disabled |
| Log level | Debug | Info | Info or Warn |
| Database | Local | Staging | Production |
| API endpoint | Local API | Staging API | Production API |
| Credentials | Development | Staging | Production |
| Monitoring | Basic | Detailed | Comprehensive |

# 🗁 Configuration Management in Applications

### 🖆 Centralized Configuration Module

Instead of accessing environment variables throughout the application, create a centralized configuration module.

Example:

```javascript
// config.js

const config = {
  environment: process.env.NODE_ENV || "development",

  port: Number(process.env.PORT || 3000),

  logLevel: process.env.LOG_LEVEL || "debug",

  database: {
    host: process.env.DATABASE_HOST || "localhost",
    port: Number(process.env.DATABASE_PORT || 5432),
    name: process.env.DATABASE_NAME || "app_development"
  }
};

module.exports = config;
```

Use it throughout the application:

```javascript
const config = require("./config");

console.log(config.environment);
console.log(config.port);
```

Benefits:

* Centralized configuration access.
* Consistent defaults.
* Easier testing.
* Easier maintenance.
* Reduced duplication.

### 🖆 Configuration Validation

Applications should validate required configuration before starting.

Example:

```javascript
const requiredVariables = [
  "DATABASE_HOST",
  "DATABASE_NAME"
];

const missingVariables = requiredVariables.filter(
  (name) => !process.env[name]
);

if (missingVariables.length > 0) {
  throw new Error(
    `Missing configuration: ${missingVariables.join(", ")}`
  );
}
```

A stronger configuration system should also validate:

* Data types.
* Allowed values.
* Numeric ranges.
* URL formats.
* Required combinations.
* Environment-specific constraints.

Failing early is better than discovering invalid configuration during application execution.

### 🖆 Configuration Schema

A schema defines the expected structure and validation rules for configuration.

Example using Zod:

```javascript
const { z } = require("zod");

const configSchema = z.object({
  NODE_ENV: z.enum([
    "development",
    "test",
    "production"
  ]),

  PORT: z.coerce.number().int().min(1).max(65535),

  DATABASE_URL: z.string().url()
});

const config = configSchema.parse(process.env);

module.exports = config;
```

Schema validation prevents invalid configuration from silently entering the application.

# 🗁 Configuration in Docker

### 🖆 Docker Environment Variables

Docker supports environment variables during container creation.

```bash
docker run -d \
  --name my-app \
  -p 3000:3000 \
  -e NODE_ENV=production \
  -e PORT=3000 \
  my-app:1.0.0
```

Inspect container environment configuration:

```bash
docker inspect my-app
```

Avoid using inspection output carelessly when containers contain sensitive environment variables.

### 🖆 Docker Environment Files

Create an environment file:

```env
NODE_ENV=production
PORT=3000
LOG_LEVEL=info
```

Run the container:

```bash
docker run -d \
  --name my-app \
  --env-file .env.production \
  -p 3000:3000 \
  my-app:1.0.0
```

Environment files should be protected from accidental source control commits when they contain sensitive information.

### 🖆 Docker Compose Configuration

Example:

```yaml
services:
  app:
    image: my-app:1.0.0

    ports:
      - "3000:3000"

    environment:
      NODE_ENV: production
      PORT: 3000
      LOG_LEVEL: info

    restart: unless-stopped
```

Docker Compose also supports environment files:

```yaml
services:
  app:
    image: my-app:1.0.0

    env_file:
      - .env.production
```

For production secrets, prefer dedicated secret management mechanisms rather than relying on ordinary environment files.

# 🗁 Configuration in Kubernetes

### 🖆 ConfigMaps

A Kubernetes ConfigMap stores non-confidential configuration data.

Example:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: production

data:
  NODE_ENV: production
  LOG_LEVEL: info
  PORT: "3000"
```

Create it:

```bash
kubectl apply -f configmap.yaml
```

Use it in a Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: application

spec:
  replicas: 2

  selector:
    matchLabels:
      app: application

  template:
    metadata:
      labels:
        app: application

    spec:
      containers:
        - name: application
          image: my-app:1.0.0

          envFrom:
            - configMapRef:
                name: app-config
```

ConfigMaps can also be mounted as files.

### 🖆 Kubernetes Secrets

Kubernetes Secrets are intended for confidential configuration data.

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
  namespace: production

type: Opaque

stringData:
  DATABASE_PASSWORD: example-password
```

Use the Secret in a Deployment:

```yaml
env:
  - name: DATABASE_PASSWORD
    valueFrom:
      secretKeyRef:
        name: app-secrets
        key: DATABASE_PASSWORD
```

Base64 encoding in Kubernetes Secret manifests is not encryption. Production environments should configure appropriate encryption at rest, RBAC restrictions, and secret access controls.

### 🖆 ConfigMap vs Secret

| Feature | ConfigMap | Secret |
|---|---|---|
| Purpose | Non-sensitive settings | Confidential values |
| Typical data | Log level, feature settings | Passwords, tokens |
| Storage representation | Plain configuration data | Base64-encoded data in common representations |
| Access control | Kubernetes RBAC | Kubernetes RBAC |
| Encryption at rest | Depends on cluster configuration | Requires appropriate cluster configuration |

# 🗁 Configuration and Secrets Separation

### 🖆 Why Separate Secrets?

Not all configuration values are equally sensitive.

Examples of non-sensitive configuration:

```env
PORT=3000
LOG_LEVEL=info
FEATURE_NEW_UI=true
```

Examples of sensitive configuration:

```env
DATABASE_PASSWORD=...
API_TOKEN=...
PRIVATE_KEY=...
```

Sensitive values should be managed separately from ordinary configuration.

### 🖆 External Secrets Management

Common secrets management solutions include:

* HashiCorp Vault.
* AWS Secrets Manager.
* Azure Key Vault.
* Google Cloud Secret Manager.
* Kubernetes Secrets with appropriate protections.
* CI/CD platform environment secrets.

Applications should receive only the secrets they need.

### 🖆 Secret Injection During Deployment

A deployment system can retrieve secrets from a secrets manager and provide them to an application at runtime.

```mermaid id="9f8u2z"
flowchart TD
    A[Deployment Pipeline] --> B[Authenticate]
    B --> C[Secrets Manager]
    C --> D[Retrieve Authorized Secrets]
    D --> E[Application Runtime]
    E --> F[Connect to Required Services]
```

Do not write secret values into build logs, public artifacts, or source-controlled configuration files.

# 🗁 Configuration Versioning

### 🖆 Version-Controlled Configuration

Configuration files that do not contain secrets can be maintained in Git.

Example:

```text
project/
├── src/
├── config/
│   ├── default.yaml
│   ├── development.yaml
│   └── staging.yaml
├── .gitignore
└── package.json
```

Version control provides:

* Configuration history.
* Change review.
* Traceability.
* Collaboration.
* Rollback of configuration changes.

### 🖆 Configuration Changes and Releases

Configuration changes can affect application behavior even when application code remains unchanged.

Examples:

* Changing a database endpoint.
* Increasing request timeout.
* Disabling a feature flag.
* Changing cache settings.
* Modifying connection pool size.

Treat significant configuration changes as controlled operational changes.

### 🖆 Immutable Configuration

Immutable configuration is configuration that is not modified unexpectedly after deployment.

Instead of manually editing a running server, update the version-controlled configuration and apply the change through automation.

This improves reproducibility and auditability.

# 🗁 Configuration Drift

### 🖆 What Is Configuration Drift?

Configuration drift occurs when the actual runtime or infrastructure configuration differs from the intended configuration.

Examples:

* A production server has a manually modified port.
* A staging environment uses a different runtime version.
* A container runs with an outdated environment variable.
* A server has an unexpected package installed.
* A database has different configuration parameters.

### 🖆 Causes of Configuration Drift

Common causes include:

* Manual server modifications.
* Inconsistent deployment scripts.
* Untracked configuration changes.
* Different infrastructure provisioning procedures.
* Incomplete automation.
* Uncontrolled emergency fixes.

### 🖆 Preventing Configuration Drift

Use:

* Infrastructure as Code.
* Configuration management tools.
* Version-controlled configuration.
* Automated validation.
* Immutable deployment practices.
* Periodic configuration audits.

# 🗁 Configuration Deployment Best Practices

### 🖆 Keep Configuration Outside Application Code

Avoid embedding environment-specific values directly into application source code.

### 🖆 Use Explicit Defaults

Provide safe defaults where appropriate, but fail fast when mandatory configuration is missing.

### 🖆 Validate Configuration at Startup

Check required values, formats, and constraints before accepting traffic.

### 🖆 Separate Secrets

Never commit production passwords, tokens, or private keys to source control.

### 🖆 Apply Least Privilege

Give each application and deployment process access only to the configuration and secrets it requires.

### 🖆 Maintain Configuration History

Track non-sensitive configuration changes in version control.

### 🖆 Avoid Configuration Drift

Use automation to maintain consistent configuration across servers and environments.

### 🖆 Make Configuration Changes Observable

Record which configuration version was deployed and monitor its effects without exposing sensitive values.

# 🗁 Practical Exercises

### 🖆 Exercise: Environment Variable Configuration

1. Create a Node.js application.
2. Add `PORT`, `NODE_ENV`, and `LOG_LEVEL` variables.
3. Read them through `process.env`.
4. Create separate development and production configuration files.
5. Run the application with different settings.
6. Verify the runtime behavior.

### 🖆 Exercise: Configuration Validation

1. Create a centralized configuration module.
2. Define mandatory environment variables.
3. Add type and range validation.
4. Start the application without a required variable.
5. Observe the startup failure.
6. Supply valid configuration.
7. Verify successful startup.

### 🖆 Exercise: Docker Configuration

1. Build a Docker image.
2. Run it with environment variables.
3. Create a separate environment file.
4. Start the container using `--env-file`.
5. Change the application log level.
6. Verify the behavior without rebuilding the image.

### 🖆 Exercise: Kubernetes ConfigMaps

1. Create a Kubernetes namespace.
2. Create a ConfigMap.
3. Reference it from a Deployment.
4. Deploy the application.
5. Inspect the container environment.
6. Update a ConfigMap value.
7. Verify how the application receives configuration changes.

### 🖆 Exercise: Configuration Drift Detection

1. Create two equivalent test servers.
2. Apply a common Ansible configuration.
3. Manually modify one server.
4. Run configuration validation.
5. Identify the difference.
6. Reapply the intended configuration.
7. Verify consistency.

# 🗁 Key Takeaways

* Deployment configuration controls application behavior in different environments.
* Environment variables, configuration files, command-line arguments, and runtime settings are common configuration sources.
* Configuration should be separated from application code.
* Configuration precedence must be explicit.
* Development, staging, and production require environment-specific settings.
* Centralized configuration modules improve maintainability.
* Configuration validation prevents invalid runtime settings.
* Docker and Kubernetes provide mechanisms for supplying application configuration.
* Secrets must be separated from ordinary configuration and protected.
* Version control improves configuration traceability.
* Infrastructure as Code and configuration management help prevent configuration drift.
* Configuration changes should be reviewed, deployed, and monitored systematically.
