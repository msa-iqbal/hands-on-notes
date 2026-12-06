# Configuration Files

Configuration files store settings that control how applications, services, and infrastructure behave. They allow software to separate operational settings from application logic, making systems easier to configure, deploy, maintain, and operate across different environments.

Common configuration files include JSON, YAML, TOML, INI, XML, JavaScript, TypeScript, and properties files.

Although configuration files are primarily used for application settings, they may also contain sensitive information such as database passwords, API keys, private keys, and service credentials.

Secure configuration management therefore requires careful handling of file permissions, secret separation, validation, version control, deployment, and access control.

# 🗁 Learning Objectives

After completing this document, you should understand:

* What configuration files are and why applications use them.
* Common configuration-file formats.
* The difference between configuration and secrets.
* How configuration files are loaded in Node.js applications.
* How to separate configuration across environments.
* How to validate configuration safely.
* Security risks associated with configuration files.
* How to prevent accidental credential exposure.
* How Docker and deployment systems handle configuration files.
* Best practices for managing configuration securely.

# 🗁 What Are Configuration Files?

A configuration file contains settings that determine how an application or system operates.

Instead of embedding settings directly into source code, an application reads them from an external file.

For example:

```json id="j0w3pn"
{
  "application": {
    "name": "inventory-api",
    "environment": "development",
    "port": 3000
  },
  "database": {
    "host": "localhost",
    "port": 5432,
    "database": "inventory"
  },
  "logging": {
    "level": "debug"
  }
}
```

This allows developers and operators to change application behavior without modifying the application's business logic.

# 🗁 Why Configuration Files Are Used

Configuration files provide several benefits:

* Separate operational settings from source code.
* Support multiple deployment environments.
* Make application behavior easier to customize.
* Improve maintainability.
* Centralize configuration values.
* Simplify deployment automation.
* Allow structured configuration.
* Support validation and documentation.
* Reduce duplicated configuration across modules.

For example, the same application can use different database hosts in development, staging, and production without changing its source code.

# 🗁 Common Configuration File Formats

Different formats provide different syntax and capabilities.

| Format | Extension | Common use |
|---|---|---|
| JSON | `.json` | Application configuration and APIs |
| YAML | `.yaml`, `.yml` | Docker Compose and Kubernetes |
| TOML | `.toml` | Application and tool configuration |
| INI | `.ini` | Simple application settings |
| XML | `.xml` | Enterprise and legacy configuration |
| JavaScript | `.js`, `.cjs`, `.mjs` | Executable configuration |
| TypeScript | `.ts` | Typed application configuration |
| Properties | `.properties` | Java application configuration |

# 🗁 JSON Configuration

JSON is a structured data format commonly used for application configuration.

Example:

```json id="ct5vzw"
{
  "app": {
    "name": "inventory-api",
    "port": 3000
  },
  "database": {
    "host": "localhost",
    "port": 5432
  },
  "features": {
    "registration": true,
    "maintenanceMode": false
  }
}
```

Advantages:

* Simple and widely supported.
* Native support in JavaScript.
* Easy to parse.
* Supports nested objects and arrays.
* Suitable for structured application settings.

Limitations:

* Does not support comments in standard JSON.
* Requires quoted property names.
* Does not support native environment-variable substitution.
* Does not support functions or executable expressions.

Load JSON in Node.js:

```typescript id="w8zih4"
import config from "./config.json" with {
  type: "json",
};

console.log(config.app.name);
```

The exact import syntax depends on the Node.js version and module configuration. Alternatively, use `readFile` and `JSON.parse` for explicit loading.

# 🗁 YAML Configuration

YAML is commonly used for infrastructure and deployment configuration.

Example:

```yaml id="mbjfgw"
application:
  name: inventory-api
  environment: development
  port: 3000

database:
  host: localhost
  port: 5432
  name: inventory

features:
  registration: true
  maintenanceMode: false
```

Advantages:

* Human-readable structure.
* Supports comments.
* Supports nested configuration.
* Widely used in Kubernetes and Docker Compose.
* Suitable for infrastructure-as-code workflows.

Security considerations:

* Avoid unsafe YAML deserialization.
* Use maintained parsers.
* Validate parsed values.
* Avoid untrusted custom tags and executable object construction.
* Be careful with implicit type conversion.

YAML is a data format, but parser features can introduce risks if untrusted input is processed using unsafe deserialization behavior.

# 🗁 TOML Configuration

TOML is designed to be easy to read and write.

Example:

```toml id="k53f4g"
[application]
name = "inventory-api"
environment = "development"
port = 3000

[database]
host = "localhost"
port = 5432
name = "inventory"

[features]
registration = true
maintenance_mode = false
```

TOML is useful for tools and applications that benefit from a simple, structured configuration format.

# 🗁 INI Configuration

INI is a traditional format that organizes settings into sections.

Example:

```ini id="e5b0cq"
[application]
name=inventory-api
environment=development
port=3000

[database]
host=localhost
port=5432
name=inventory
```

INI is suitable for relatively simple settings, but its behavior can vary between parsers.

For complex applications, structured formats with stronger validation may be preferable.

# 🗁 XML Configuration

XML is used in many enterprise systems, Java applications, and legacy platforms.

Example:

```xml id="cc9m7j"
<configuration>
    <application>
        <name>inventory-api</name>
        <environment>development</environment>
        <port>3000</port>
    </application>

    <database>
        <host>localhost</host>
        <port>5432</port>
    </database>
</configuration>
```

Security considerations include:

* Disable external entity processing when unnecessary.
* Prevent XML External Entity (XXE) vulnerabilities.
* Validate XML against appropriate schemas.
* Avoid processing untrusted XML with unsafe parser settings.

# 🗁 Configuration vs Secrets

Configuration files and secret stores serve different purposes.

| Information | Example | Recommended handling |
|---|---|---|
| Application name | `inventory-api` | Configuration file |
| Application port | `3000` | Configuration file |
| Database hostname | `db.internal` | Configuration file |
| Logging level | `info` | Configuration file |
| Database password | Credential | Secrets manager |
| API key | Credential | Secrets manager |
| JWT private key | Cryptographic secret | KMS, HSM, or secrets manager |
| Encryption key | Cryptographic secret | Dedicated key-management system |

A configuration file may contain a reference to a secret without containing the secret itself.

Example:

```yaml id="f70e8j"
database:
  host: db.internal
  port: 5432
  username: inventory_service
  password_secret_ref: production/inventory/database-password
```

The application can use the reference to retrieve the actual credential from an approved secrets-management platform.

# 🗁 The Risk of Hardcoded Secrets

A configuration file may accidentally become a credential repository.

Example of an insecure configuration:

```json id="q61w6q"
{
  "database": {
    "host": "db.internal",
    "username": "admin",
    "password": "real-production-password"
  },
  "payment": {
    "apiKey": "real-payment-api-key"
  }
}
```

Potential exposure locations include:

* Git repositories.
* Developer backups.
* Deployment artifacts.
* Container images.
* Shared folders.
* Application logs.
* CI/CD build output.
* Configuration-management repositories.

Prefer references to externally managed secrets.

# 🗁 Separate Configuration by Environment

Applications commonly require different configuration for development, testing, staging, and production.

A typical directory structure:

```text
config/
├── default.json
├── development.json
├── test.json
├── staging.json
└── production.json
```

Example development configuration:

```json id="4n8wtf"
{
  "app": {
    "environment": "development",
    "port": 3000
  },
  "database": {
    "host": "localhost",
    "database": "inventory_dev"
  },
  "logging": {
    "level": "debug"
  }
}
```

Example production configuration:

```json id="zfdq81"
{
  "app": {
    "environment": "production",
    "port": 3000
  },
  "database": {
    "host": "db.internal",
    "database": "inventory_prod"
  },
  "logging": {
    "level": "warn"
  }
}
```

Production credentials should not be stored in committed environment-specific files.

# 🗁 Configuration Loading Order

Applications may combine configuration from multiple sources.

A common precedence model is:

1. Application defaults.
2. Environment-specific configuration files.
3. Environment variables.
4. External secrets manager.
5. Explicit runtime overrides.

```mermaid id="6dhvvs"
flowchart TD
    A[Application Defaults] --> E[Configuration Resolver]
    B[Environment Configuration] --> E
    C[Environment Variables] --> E
    D[Secrets Manager] --> E
    E --> F[Validation]
    F --> G[Immutable Runtime Configuration]
    G --> H[Application Modules]
```

The exact precedence rules should be documented and consistent.

For example, a production deployment should not accidentally allow a development configuration file to override production settings.

# 🗁 Load Configuration in Node.js

Node.js applications can load configuration files using built-in modules.

Example using JSON:

```typescript id="w5b74q"
import { readFile } from "node:fs/promises";

interface AppConfig {
  app: {
    name: string;
    port: number;
  };
  database: {
    host: string;
    port: number;
    name: string;
  };
}

const raw = await readFile(
  new URL("./config.json", import.meta.url),
  "utf8"
);

const config = JSON.parse(raw) as AppConfig;

console.log(config.app.name);
```

The TypeScript assertion describes the expected type to the compiler. It does not validate the actual JSON data at runtime.

Use runtime schema validation when configuration may be incomplete, malformed, or externally controlled.

# 🗁 Validate Configuration with Zod

Zod can validate parsed configuration before the application starts.

Install:

```bash id="zv1vph"
npm install zod
```

Define a schema:

```typescript id="d46ogk"
import { z } from "zod";

const configSchema = z.object({
  app: z.object({
    name: z.string().min(1),
    port: z.number().int().min(1).max(65535),
  }),

  database: z.object({
    host: z.string().min(1),
    port: z.number().int().min(1).max(65535),
    name: z.string().min(1),
  }),

  logging: z.object({
    level: z.enum([
      "debug",
      "info",
      "warn",
      "error",
    ]),
  }),
});

const result = configSchema.safeParse(config);

if (!result.success) {
  throw new Error(
    "Application configuration is invalid"
  );
}

export const appConfig = Object.freeze(
  result.data
);
```

This provides runtime validation and prevents malformed settings from silently reaching application modules.

# 🗁 Avoid Executing Untrusted Configuration

Some configuration systems support executable JavaScript or custom scripting.

For example:

```javascript
module.exports = {
  port: 3000,
  database: {
    host: "localhost",
  },
};
```

This can be useful for trusted application-owned configuration.

However, executable configuration is fundamentally different from parsing ordinary data.

Never execute configuration code obtained from an untrusted source.

Avoid unsafe dynamic evaluation such as:

```javascript
eval(configurationText);
```

Prefer data formats such as JSON or TOML when executable behavior is unnecessary.

# 🗁 File Permissions

Configuration files containing sensitive information should have restrictive filesystem permissions.

On Linux, a private configuration file may use:

```bash
chmod 600 production-config.json
```

This typically grants read and write access only to the file owner.

A dedicated application user should own the file when appropriate.

Inspect permissions:

```bash
ls -l production-config.json
```

Avoid making credential-bearing files readable by every local user.

```bash
chmod 644 production-config.json
```

The latter grants read permission to other users and is generally unsuitable for files containing secrets.

File permissions are one layer of protection. They do not protect against compromised privileged accounts or insecure backups.

# 🗁 Protect Configuration Files in Git

Keep sensitive configuration files out of version control.

Example `.gitignore`:

```gitignore
# Local configuration
config/local.json
config/development.local.json

# Sensitive deployment configuration
config/production.local.json
config/secrets/

# Private cryptographic files
*.pem
*.key
*.p12
*.pfx
```

Commit safe templates instead:

```text
config/
├── default.example.json
├── development.example.json
└── production.example.json
```

If a secret has already been committed, adding it to `.gitignore` is not enough.

The credential must be revoked or rotated. Historical repository content must also be addressed according to the organization's incident-response procedure.

# 🗁 Docker Configuration Files

Docker Compose commonly uses YAML configuration files to define services and deployment settings.

Example:

```yaml id="v0zwxa"
services:
  api:
    image: inventory-api
    ports:
      - "3000:3000"
    environment:
      APP_ENV: production
      APP_PORT: "3000"

  database:
    image: postgres:17
    environment:
      POSTGRES_DB: inventory
      POSTGRES_USER: inventory_user
```

Avoid placing production passwords directly in committed Compose files.

For local development, use an untracked environment file. For production, prefer dedicated secret-management integrations or supported secret mechanisms.

# 🗁 Kubernetes Configuration Files

Kubernetes uses YAML manifests for application configuration and infrastructure resources.

ConfigMaps are suitable for non-confidential configuration.

Example:

```yaml id="qcxzcd"
apiVersion: v1
kind: ConfigMap
metadata:
  name: inventory-config
data:
  APP_ENV: production
  APP_PORT: "3000"
  LOG_LEVEL: info
```

Secrets are used for sensitive values, but their protection depends on Kubernetes encryption-at-rest settings, RBAC, node security, and access to the Kubernetes API.

Do not assume that putting a password in a Kubernetes Secret automatically makes the entire deployment secure.

# 🗁 Prevent Configuration Disclosure

Configuration files can accidentally become accessible through web servers, static-file hosting, backups, and misconfigured reverse proxies.

Important controls:

* Keep private configuration outside public web roots.
* Restrict access to deployment directories.
* Prevent accidental static serving of configuration files.
* Avoid exposing application debug endpoints.
* Disable directory listing where unnecessary.
* Exclude configuration files from public build artifacts.
* Protect backups and deployment archives.
* Monitor for unexpected configuration access.

A typical application structure:

```text
inventory-api/
├── src/
├── public/
│   ├── index.html
│   └── assets/
├── config/
│   └── production.json
├── .env
├── package.json
└── server.js
```

The `config/` directory and `.env` file should remain outside the publicly served `public/` directory.

# 🗁 Configuration Change Management

Configuration changes can alter application security and availability.

Examples include:

* Changing database endpoints.
* Disabling authentication.
* Modifying CORS policies.
* Changing TLS settings.
* Updating trusted issuer or audience values.
* Modifying service permissions.
* Enabling debugging in production.

Use a controlled change-management process:

1. Identify the configuration change.
2. Review its security impact.
3. Validate the new configuration.
4. Test it in a non-production environment.
5. Approve production deployment.
6. Apply the change.
7. Verify application behavior.
8. Record the change and rollback procedure.

Configuration should be versioned when appropriate, but sensitive values should not be exposed in version-control history.

# 🗁 Configuration Testing

Test configuration files before deploying applications.

Useful test cases:

| Test | Expected result |
|---|---|
| Missing required property | Validation fails |
| Invalid port | Validation fails |
| Unsupported logging level | Validation fails |
| Malformed JSON | Parsing fails |
| Incorrect database hostname format | Validation fails |
| Production debug mode enabled unexpectedly | Policy validation fails |
| Missing secret reference | Startup or deployment fails |
| Unknown configuration key | Rejected when strict schema policy is enabled |

Automated validation reduces the risk of incorrect configuration reaching production.

# 🗁 Common Security Mistakes

| Mistake | Risk | Recommended practice |
|---|---|---|
| Storing passwords in committed JSON files | Credential exposure | Use a secrets manager |
| Publicly serving configuration directories | Information disclosure | Keep private files outside public roots |
| Using permissive file permissions | Unauthorized local access | Restrict filesystem access |
| Executing untrusted configuration | Code execution | Parse data with safe libraries |
| Using one configuration for all environments | Cross-environment exposure | Separate environments |
| Exposing debug configuration | Information disclosure | Disable production debugging |
| Assuming YAML is automatically safe | Unsafe parsing behavior | Use maintained safe parsers |
| Ignoring configuration validation | Runtime failures | Validate before startup |
| Committing secrets and adding `.gitignore` afterward | Historical exposure remains | Rotate credentials and address repository history |
| Placing private keys in build artifacts | Key compromise | Use secure runtime key delivery |

# 🗁 Production Configuration Checklist

**Configuration design**

* [ ] Configuration is separated from business logic.
* [ ] File formats are consistent and documented.
* [ ] Configuration is organized by environment.
* [ ] Required values are validated.
* [ ] Unknown or invalid settings are handled explicitly.
* [ ] Runtime configuration is centralized.

**Secret protection**

* [ ] Production credentials are not stored in committed configuration files.
* [ ] Secret references are used where appropriate.
* [ ] Sensitive files have restrictive permissions.
* [ ] Private configuration is outside public web roots.
* [ ] Configuration backups are protected.
* [ ] Credentials are excluded from logs and diagnostic output.

**Deployment and operations**

* [ ] Docker images do not contain sensitive configuration.
* [ ] Kubernetes configuration uses appropriate access controls.
* [ ] Configuration changes are reviewed.
* [ ] Production settings are tested before deployment.
* [ ] Rollback procedures exist.
* [ ] Configuration access and changes are auditable.

# 🗁 Summary

Configuration files provide a structured and maintainable way to control application behavior independently of source code.

Formats such as JSON, YAML, TOML, INI, and XML are useful for different application and infrastructure requirements.

However, configuration files must be treated carefully when they contain sensitive information. Separate configuration from secrets, restrict file access, validate configuration before startup, protect deployment artifacts, and use dedicated secrets-management systems for production credentials.

# 🗁 References

* [OWASP Configuration Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Configuration_Cheat_Sheet.html)
* [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
* [Node.js File System Documentation](https://nodejs.org/api/fs.html)
* [Node.js JSON Modules](https://nodejs.org/api/esm.html#json-modules)
* [Docker Compose Documentation](https://docs.docker.com/compose/)
* [Docker Compose Secrets](https://docs.docker.com/reference/compose-file/secrets/)
* [Kubernetes ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
* [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
* [Zod Documentation](https://zod.dev/)
* [TOML Specification](https://toml.io/en/)
* [YAML Specification](https://yaml.org/spec/)
