# Docker Secrets Management

Secrets management is the practice of securely storing, distributing, accessing, rotating, and protecting sensitive information used by applications and infrastructure.

Containerized applications frequently require credentials and confidential configuration to communicate with databases, APIs, message brokers, cloud services, and other systems.

Examples of secrets include:

* Database passwords.
* API keys.
* Authentication tokens.
* SSH private keys.
* TLS certificates and private keys.
* Cloud provider credentials.
* Encryption keys.
* Signing keys.

Docker provides mechanisms for handling sensitive information, but secure secrets management also requires appropriate deployment architecture, access control, and operational procedures.

# 🗁 What Are Docker Secrets?

Docker secrets are sensitive data objects intended to be made available to authorized containerized services without embedding their values directly into container images.

In Docker Swarm, secrets are managed by the Swarm control plane and distributed securely to authorized services.

Inside an authorized Swarm service container, a secret is normally available as a file under:

```text
/run/secrets/
```

For example:

```text
/run/secrets/database_password
/run/secrets/api_key
/run/secrets/tls_certificate
```

Applications read the secret contents from these files.

This approach helps separate sensitive information from application images and ordinary configuration.

# 🗁 Why Secrets Management Matters

Hardcoded credentials and poorly managed secrets create significant security risks.

Consider this Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

ENV DATABASE_PASSWORD=my-secret-password

COPY . .

CMD ["node", "server.js"]
```

The password becomes part of the image configuration.

Anyone with sufficient access to inspect the image may retrieve the value.

Another problematic approach is passing sensitive information through command-line arguments:

```bash
docker run \
  -e DATABASE_PASSWORD=my-secret-password \
  my-app
```

Environment variables are convenient, but they may be exposed through container inspection, process environments, diagnostic tools, logs, or application debugging.

A dedicated secrets-management mechanism provides better control over sensitive information.

# 🗁 Docker Secrets Architecture

Docker Swarm manages secrets through its control plane.

```mermaid id="r8m3qv"
flowchart TD
    A["Administrator"] --> B["Create Secret"]
    B --> C["Docker Swarm Manager"]
    C --> D["Encrypted Secret Management"]
    D --> E["Authorized Service"]
    E --> F["Container Filesystem"]
    F --> G["Application Reads Secret"]
```

Important characteristics:

* Secrets are created and managed by Swarm.
* Secret distribution is restricted to authorized services.
* Swarm managers manage secret metadata and distribution.
* Secret data is encrypted in the Swarm Raft log.
* Secrets are mounted into authorized service containers.
* Secret files are made available through an in-memory filesystem mechanism.

Swarm secrets are not a general-purpose feature of every Docker container. They are specifically designed for Docker Swarm services.

# 🗁 Docker Swarm Initialization

Docker Secrets require an initialized Swarm.

Initialize Swarm:

```bash
docker swarm init
```

Check Swarm status:

```bash
docker info --format '{{.Swarm.LocalNodeState}}'
```

Expected output:

```text
active
```

List Swarm nodes:

```bash
docker node ls
```

A single-node Swarm is sufficient for learning and testing Docker Secrets.

For production, a multi-node Swarm should use secure manager and worker communication, controlled node membership, and appropriate availability planning.

# 🗁 Creating Docker Secrets

Docker provides the `docker secret create` command.

Its general syntax is:

```bash
docker secret create SECRET_NAME FILE
```

Create a password file:

```bash
printf '%s' 'strong-database-password' > db_password.txt
```

Create a Docker secret:

```bash
docker secret create database_password db_password.txt
```

Create a secret directly from standard input:

```bash
printf '%s' 'strong-database-password' \
  | docker secret create database_password -
```

The `-` indicates that the secret content is read from standard input.

Avoid putting actual secret values directly into shell command history or shared scripts.

# 🗁 Listing Docker Secrets

List available secrets:

```bash
docker secret ls
```

Example output:

```text
ID          NAME                 DRIVER    CREATED
abc123      database_password              2 minutes ago
```

Inspect a secret:

```bash
docker secret inspect database_password
```

Inspection displays metadata, not the secret value.

Docker intentionally does not provide a command to retrieve the original plaintext secret through `docker secret inspect`.

# 🗁 Granting Secrets to Services

Creating a secret does not automatically make it available to every container.

A secret must be explicitly granted to a Swarm service.

Create a service with a secret:

```bash
docker service create \
  --name web-app \
  --secret database_password \
  nginx:stable
```

The secret becomes available inside the service task at:

```text
/run/secrets/database_password
```

Inspect service configuration:

```bash
docker service inspect web-app
```

List running service tasks:

```bash
docker service ps web-app
```

Only services that have been granted access should receive the secret.

# 🗁 Reading Secrets Inside Containers

Applications can read secrets as ordinary files.

For example, a Node.js application can load a secret:

```javascript
const fs = require("node:fs");

const databasePassword = fs.readFileSync(
  "/run/secrets/database_password",
  "utf8"
).trim();

console.log("Database password loaded successfully");
```

Avoid printing secret values to application logs.

A Python application can read the same secret:

```python
from pathlib import Path

database_password = Path(
    "/run/secrets/database_password"
).read_text().strip()
```

A shell script can read it:

```bash
DATABASE_PASSWORD="$(cat /run/secrets/database_password)"
```

The application should handle missing files, invalid credentials, and connection failures appropriately.

# 🗁 Using Secrets with Docker Compose

Docker Compose supports secret declarations and service-level secret access.

Example project structure:

```text
my-project/
├── compose.yaml
├── app/
│   └── server.js
└── secrets/
    └── database_password.txt
```

Example Compose configuration:

```yaml
services:
  app:
    image: example-app:1.0.0

    secrets:
      - database_password

    environment:
      DATABASE_PASSWORD_FILE: /run/secrets/database_password

secrets:
  database_password:
    file: ./secrets/database_password.txt
```

The application receives the secret through:

```text
/run/secrets/database_password
```

Compose mounts file-backed secrets into the service without placing their contents directly into the image.

However, file-backed Compose secrets are not equivalent to Docker Swarm's encrypted secret-management system.

On ordinary local Compose deployments, the source file remains on the host. Host filesystem permissions, backups, access control, and secret rotation must be managed separately.

# 🗁 Using Secrets with PostgreSQL

A PostgreSQL container can receive its initial database password through a secret file.

Example:

```yaml
services:
  database:
    image: postgres:17

    environment:
      POSTGRES_DB: application
      POSTGRES_USER: app_user
      POSTGRES_PASSWORD_FILE: /run/secrets/postgres_password

    secrets:
      - postgres_password

    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:

secrets:
  postgres_password:
    file: ./secrets/postgres_password.txt
```

The official PostgreSQL image supports `POSTGRES_PASSWORD_FILE`, allowing the password to be read from a file.

This configuration handles initial database credential setup. It does not automatically rotate an existing PostgreSQL user's password when the secret file changes.

Credential rotation must also update the actual database account and any applications that use it.

# 🗁 Using Secrets with MySQL

The official MySQL image supports file-based initialization variables.

Example:

```yaml
services:
  database:
    image: mysql:8.4

    environment:
      MYSQL_DATABASE: application
      MYSQL_USER: app_user
      MYSQL_PASSWORD_FILE: /run/secrets/mysql_password
      MYSQL_ROOT_PASSWORD_FILE: /run/secrets/mysql_root_password

    secrets:
      - mysql_password
      - mysql_root_password

    volumes:
      - mysql_data:/var/lib/mysql

volumes:
  mysql_data:

secrets:
  mysql_password:
    file: ./secrets/mysql_password.txt

  mysql_root_password:
    file: ./secrets/mysql_root_password.txt
```

The password files must exist before the containers are started.

As with PostgreSQL, changing the secret file does not automatically update credentials in an already initialized database.

# 🗁 External Secrets Management

For larger production environments, a dedicated secrets-management platform may be preferable to local secret files.

Common solutions include:

| Tool | Purpose |
|---|---|
| HashiCorp Vault | Centralized secret storage and access management |
| AWS Secrets Manager | Managed secrets for AWS workloads |
| Azure Key Vault | Secrets, keys, and certificate management |
| Google Cloud Secret Manager | Managed secret storage on Google Cloud |
| Kubernetes Secrets | Kubernetes API resources for sensitive configuration |
| SOPS | Encryption of configuration files and secrets |
| External Secrets Operator | Synchronizes external secrets into Kubernetes |

These solutions can provide:

* Centralized secret storage.
* Fine-grained access policies.
* Secret versioning.
* Automated rotation.
* Audit logs.
* Integration with identity systems.
* Dynamic credentials in supported systems.

The appropriate solution depends on infrastructure, compliance requirements, deployment platform, and operational complexity.

# 🗁 Build-Time Secrets with Docker BuildKit

Some secrets are needed during image construction rather than during application runtime.

Examples include:

* Private package registry tokens.
* Private repository credentials.
* Authenticated artifact downloads.
* Private dependency access.

Do not copy these credentials into the build context or Docker image.

Docker BuildKit provides temporary secret mounts.

Example Dockerfile:

```dockerfile
# syntax=docker/dockerfile:1

FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    npm ci

COPY . .

RUN npm run build

FROM node:22-alpine

WORKDIR /app

COPY --from=build /app/dist ./dist

CMD ["node", "dist/server.js"]
```

Build the image:

```bash
docker build \
  --secret id=npmrc,src=$HOME/.npmrc \
  -t my-app:1.0.0 .
```

The secret is mounted temporarily during the relevant build instruction.

It is not automatically committed into the resulting image layer.

# 🗁 Secret Rotation

Secret rotation is the process of replacing an existing secret with a new value.

Regular rotation reduces the impact of exposed or compromised credentials.

A typical rotation workflow:

```mermaid id="f7u8dc"
flowchart TD
    A["Generate New Credential"] --> B["Store New Secret"]
    B --> C["Update Application Access"]
    C --> D["Deploy Updated Service"]
    D --> E["Verify Authentication"]
    E --> F{"Successful?"}
    F -->|Yes| G["Revoke Old Credential"]
    F -->|No| H["Investigate and Restore Access"]
    H --> C
```

A safe rotation procedure should:

1. Generate a new credential.
2. Store it securely.
3. Configure the application to use the new credential.
4. Deploy or restart the necessary services.
5. Verify successful authentication.
6. Revoke the old credential.
7. Record the rotation event.

For databases, applications may temporarily need both old and new credentials during a transition.

A robust design may use separate database accounts or overlapping credential validity periods to avoid downtime.

# 🗁 Updating Docker Swarm Secrets

Docker Swarm secrets are immutable.

You cannot modify the content of an existing secret.

To rotate a secret, create a new secret with a different name.

Create a replacement secret:

```bash
printf '%s' 'new-database-password' \
  | docker secret create database_password_v2 -
```

Update the service:

```bash
docker service update \
  --secret-rm database_password \
  --secret-add source=database_password_v2,target=database_password \
  web-app
```

The new secret is mounted under the same filename inside the container:

```text
/run/secrets/database_password
```

After verifying that the application works with the new credential, remove the old secret if no service still references it:

```bash
docker secret rm database_password
```

Secret rotation should be coordinated with the actual credential change in the external system, such as a database or API provider.

# 🗁 Secret Access Control

Not every service should have access to every secret.

For example:

| Service | Database password | API key | TLS private key |
|---|---|---|---|
| Web application | Required | Required | Not required |
| Database | Not required | Not required | Not required |
| Reverse proxy | Not required | Not required | Required |
| Background worker | Required | Optional | Not required |

Apply the principle of least privilege.

Only grant each service the secrets it needs to perform its intended function.

Additional controls include:

* Restrict access to secret-management commands.
* Use dedicated service identities.
* Protect host-side secret files.
* Audit secret access.
* Separate development and production credentials.
* Avoid sharing credentials between unrelated services.

# 🗁 Protecting Secret Files on the Host

When using file-backed Compose secrets, the original files remain on the host.

Protect these files using filesystem permissions and secure storage.

Example:

```bash
mkdir -p secrets

chmod 700 secrets

chmod 600 secrets/database_password.txt
```

Restrict access to the account that operates the deployment.

Avoid committing secret files to Git.

Example `.gitignore`:

```gitignore
secrets/
.env
.env.*
!.env.example
```

An example configuration file may contain placeholder values, but never actual credentials.

Host backups and developer workstations must also be included in the secret-protection strategy.

# 🗁 Common Secrets Management Mistakes

| Mistake | Risk | Better approach |
|---|---|---|
| Hardcoding credentials in Dockerfiles | Secrets exposed in image metadata or layers | Use build-time and runtime secret mechanisms |
| Committing `.env` files | Credentials exposed in source repositories | Add sensitive files to `.gitignore` |
| Passing secrets through command arguments | Exposure through history or process inspection | Use secure file or secret interfaces |
| Sharing one credential across services | Larger compromise impact | Use separate credentials |
| Never rotating secrets | Long-lived compromised credentials | Define rotation policies |
| Granting every service every secret | Excessive access | Apply least privilege |
| Logging secret values | Credential leakage | Redact sensitive data |
| Using weak file permissions | Unauthorized host access | Restrict filesystem permissions |
| Assuming secret files update database passwords | Authentication failures | Coordinate application and database rotation |
| Confusing Compose secrets with Swarm secrets | Incorrect security assumptions | Understand the deployment platform |

# 🗁 Docker Secrets Best Practices

**Storage**

* Never hardcode secrets in Dockerfiles.
* Avoid storing credentials in image layers.
* Use dedicated secret-management systems where appropriate.
* Encrypt sensitive files at rest.
* Protect backups containing secret material.

**Access control**

* Grant secrets only to authorized services.
* Apply least-privilege access.
* Use dedicated service identities.
* Restrict Docker daemon and Swarm manager access.
* Audit secret-related administrative actions.

**Deployment**

* Use Swarm secrets for Docker Swarm services.
* Use supported Compose secret mechanisms for Compose deployments.
* Use BuildKit secret mounts for build-time credentials.
* Separate secrets between environments.
* Avoid exposing credentials through logs and diagnostic output.

**Operations**

* Rotate secrets regularly.
* Revoke compromised credentials immediately.
* Monitor secret access.
* Document rotation procedures.
* Test credential replacement before production changes.

# 🗁 Docker Secrets Security Checklist

* [ ] No secrets are hardcoded in Dockerfiles.
* [ ] Credentials are excluded from build contexts.
* [ ] Sensitive files are excluded from Git.
* [ ] Build-time credentials use BuildKit secret mounts.
* [ ] Runtime secrets use an appropriate secret mechanism.
* [ ] Only authorized services receive secrets.
* [ ] Host-side secret files have restrictive permissions.
* [ ] Secrets are not printed in logs.
* [ ] Development and production credentials are separated.
* [ ] Secret rotation procedures are documented.
* [ ] Old credentials are revoked after successful rotation.
* [ ] Secret access is monitored and audited.
* [ ] Backups containing sensitive data are protected.

# 🗁 Summary

Docker secrets management protects sensitive information used by containerized applications.

Important concepts include:

* Docker Swarm secrets.
* Compose file-backed secrets.
* Secret access control.
* BuildKit build-time secrets.
* Runtime secret consumption.
* External secrets-management platforms.
* Secret rotation.
* Host filesystem protection.
* Credential auditing.

The central principle is to keep secrets separate from application images, source code, and ordinary configuration while granting access only to the services that require them.
