# Configuration File Extensions

Configuration files store settings, preferences, parameters, and instructions that control how software applications, operating systems, development tools, services, and infrastructure behave.

They allow developers and system administrators to customize software without modifying its source code.

Configuration files commonly define:

* Application settings.
* Database connections.
* Network parameters.
* Environment variables.
* Server configurations.
* Build and deployment settings.
* Dependency management.
* Logging behavior.
* Security policies.
* Infrastructure definitions.

Common configuration file extensions include:

* `.json`
* `.yaml`
* `.yml`
* `.toml`
* `.ini`
* `.conf`
* `.cfg`
* `.config`
* `.properties`
* `.env`
* `.xml`
* `.plist`
* `.editorconfig`
* `.rc`

Some configuration files have no extension. Examples include `Dockerfile`, `Makefile`, `Jenkinsfile`, and `.gitignore`.

# 🗁 Configuration File Categories

Configuration files can be organized according to their format and purpose.

| Category | Common Extensions | Purpose |
|---|---|---|
| Structured data | `.json`, `.yaml`, `.yml`, `.toml`, `.xml` | Store structured settings |
| Key-value configuration | `.ini`, `.properties`, `.conf`, `.cfg` | Define application parameters |
| Environment configuration | `.env` | Store environment-specific variables |
| System configuration | `.conf`, `.cfg`, `.ini` | Configure operating systems and services |
| Development tools | `.editorconfig`, `.prettierrc`, `.eslintrc` | Configure development environments |
| Build configuration | `.gradle`, `.gradle.kts`, `Makefile` | Define build processes |
| Container configuration | `Dockerfile`, `compose.yaml` | Configure containers and services |
| Infrastructure configuration | `.tf`, `.tfvars`, `.hcl` | Define infrastructure resources |
| Package configuration | `package.json`, `pyproject.toml` | Manage application metadata and dependencies |

# 🗁 JSON Configuration Files

JSON stands for JavaScript Object Notation. It is a lightweight text-based data interchange format commonly used for application configuration, APIs, and structured data.

| Extension | Description | Common Usage |
|---|---|---|
| `.json` | JSON document | Application settings and structured data |
| `.jsonc` | JSON with comments | Configuration files that support comments |
| `.json5` | JSON5 document | Human-friendly JSON configuration |
| `.jsonl` | JSON Lines | Line-oriented JSON records |

Example: `config.json`

```json
{
  "application": {
    "name": "example-app",
    "environment": "development",
    "debug": true
  },
  "server": {
    "host": "127.0.0.1",
    "port": 3000
  },
  "database": {
    "host": "localhost",
    "port": 5432,
    "database": "example_db"
  }
}
```

JSON does not officially support comments. JSONC and JSON5 support additional syntax, but they require compatible parsers.

Common JSON configuration files:

| Filename | Purpose |
|---|---|
| `package.json` | Node.js project metadata and dependencies |
| `tsconfig.json` | TypeScript compiler configuration |
| `jsconfig.json` | JavaScript project configuration |
| `composer.json` | PHP dependency management |
| `manifest.json` | Application or extension metadata |
| `settings.json` | Application preferences |
| `launch.json` | Debugging configuration in VS Code |
| `tasks.json` | VS Code task configuration |
| `devcontainer.json` | Development container configuration |
| `schema.json` | JSON-based schema definitions |

# 🗁 YAML Configuration Files

YAML is a human-readable data serialization language frequently used for configuration, automation, container orchestration, and infrastructure management.

Common extensions:

| Extension | Description |
|---|---|
| `.yaml` | YAML configuration file |
| `.yml` | Alternative YAML extension |

Example: `config.yaml`

```yaml
application:
  name: example-app
  environment: development
  debug: true

server:
  host: 127.0.0.1
  port: 3000

database:
  host: localhost
  port: 5432
  database: example_db
```

Common YAML configuration files:

| Filename | Purpose |
|---|---|
| `compose.yaml` | Docker Compose configuration |
| `docker-compose.yml` | Conventional Docker Compose filename |
| `kubernetes.yaml` | Kubernetes resource definitions |
| `ansible.cfg` | Ansible configuration, using INI syntax |
| `playbook.yml` | Ansible playbook |
| `values.yaml` | Helm chart configuration |
| `.gitlab-ci.yml` | GitLab CI/CD pipeline |
| `mkdocs.yml` | MkDocs configuration |
| `pubspec.yaml` | Dart and Flutter package configuration |
| `mkdocs.yaml` | Alternative MkDocs configuration filename |

YAML uses indentation to represent structure. Spaces should be used consistently rather than tabs.

# 🗁 TOML Configuration Files

TOML stands for Tom's Obvious Minimal Language. It is designed to be easy to read and write.

Common extension:

| Extension | Description |
|---|---|
| `.toml` | TOML configuration file |

Example: `config.toml`

```toml
[application]
name = "example-app"
environment = "development"
debug = true

[server]
host = "127.0.0.1"
port = 3000

[database]
host = "localhost"
port = 5432
database = "example_db"
```

Common TOML configuration files:

| Filename | Purpose |
|---|---|
| `pyproject.toml` | Python project metadata and tool configuration |
| `Cargo.toml` | Rust package and dependency configuration |
| `Cargo.lock` | Rust dependency lockfile |
| `config.toml` | General application configuration |
| `.taplo.toml` | Taplo TOML tool configuration |

# 🗁 INI Configuration Files

INI is a simple configuration format based on sections and key-value pairs.

Common extensions:

| Extension | Description |
|---|---|
| `.ini` | Initialization configuration |
| `.cfg` | Configuration file |
| `.conf` | Configuration file |

Example: `application.ini`

```ini
[application]
name = example-app
environment = development
debug = true

[server]
host = 127.0.0.1
port = 3000

[database]
host = localhost
port = 5432
database = example_db
```

Common INI-style files:

| Filename | Purpose |
|---|---|
| `php.ini` | PHP configuration |
| `my.cnf` | MySQL and MariaDB configuration |
| `my.ini` | MySQL and MariaDB configuration, especially on Windows |
| `ansible.cfg` | Ansible configuration |
| `pip.ini` | pip configuration on Windows |
| `.pypirc` | Python package index configuration |

INI does not have one universally enforced specification. Different applications may support different syntax and data types.

# 🗁 CONF and CFG Files

The `.conf` and `.cfg` extensions are commonly used for application and system configuration.

Their syntax depends on the software consuming the file.

| Extension | Description | Common Usage |
|---|---|---|
| `.conf` | Configuration file | Linux services and applications |
| `.cfg` | Configuration file | Application settings |
| `.config` | Configuration file | Software configuration |

Examples:

| Filename | Purpose |
|---|---|
| `nginx.conf` | NGINX web server configuration |
| `sshd_config` | OpenSSH server configuration |
| `redis.conf` | Redis configuration |
| `postgresql.conf` | PostgreSQL server configuration |
| `mongod.conf` | MongoDB server configuration |
| `gitconfig` | Git configuration |
| `php.ini` | PHP runtime configuration |
| `haproxy.cfg` | HAProxy configuration |
| `supervisord.conf` | Supervisor process configuration |
| `uwsgi.ini` | uWSGI configuration |

Example: `nginx.conf`

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        root /var/www/html;
        index index.html;
    }
}
```

Example: `redis.conf`

```conf
bind 127.0.0.1
port 6379
protected-mode yes
```

# 🗁 Environment Variable Files

Environment variables provide configuration values to processes without requiring those values to be hardcoded into application source files.

The `.env` extension is commonly used for files containing environment variable assignments.

Example: `.env`

```dotenv
APP_NAME=example-app
APP_ENV=development
APP_DEBUG=true
APP_PORT=3000

DB_HOST=localhost
DB_PORT=5432
DB_NAME=example_db
DB_USER=app_user
DB_PASSWORD=replace_with_a_secret
```

Common environment-related filenames:

| Filename | Purpose |
|---|---|
| `.env` | Default environment variable file |
| `.env.example` | Example environment configuration |
| `.env.local` | Local environment configuration in supported frameworks |
| `.env.development` | Development environment configuration |
| `.env.production` | Production environment configuration |
| `.env.test` | Test environment configuration |
| `.env.development.local` | Local development overrides in supported frameworks |
| `.env.production.local` | Local production overrides in supported frameworks |

These naming conventions are framework-dependent. Not every application automatically loads every `.env` variant.

Load a `.env` file in Node.js using the built-in environment-file option in supported Node.js versions:

```bash
node --env-file=.env app.js
```

Alternatively, use the `dotenv` package:

```javascript
import dotenv from "dotenv";

dotenv.config();

console.log(process.env.APP_NAME);
```

Read environment variables in Python:

```python
import os

app_name = os.getenv("APP_NAME", "default-app")

print(app_name)
```

The `.env` format is a convention rather than a universal operating-system standard.

# 🗁 XML Configuration Files

XML stands for Extensible Markup Language. It represents structured data using elements and attributes.

Common extension:

| Extension | Description |
|---|---|
| `.xml` | XML document |

Example: `config.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<application>
    <name>example-app</name>
    <environment>development</environment>

    <server>
        <host>127.0.0.1</host>
        <port>3000</port>
    </server>

    <database>
        <host>localhost</host>
        <port>5432</port>
    </database>
</application>
```

Common XML configuration files:

| Filename | Purpose |
|---|---|
| `pom.xml` | Maven project configuration |
| `web.xml` | Java web application deployment descriptor |
| `AndroidManifest.xml` | Android application manifest |
| `app.config` | .NET application configuration |
| `web.config` | ASP.NET application configuration |
| `logback.xml` | Logback logging configuration |
| `hibernate.cfg.xml` | Hibernate configuration |
| `spring.xml` | Spring configuration in applications using XML configuration |

# 🗁 Properties Files

Properties files store configuration as key-value pairs. They are widely associated with Java applications.

Common extension:

| Extension | Description |
|---|---|
| `.properties` | Java properties configuration |

Example: `application.properties`

```properties
app.name=example-app
app.environment=development
app.debug=true

server.host=127.0.0.1
server.port=3000

spring.datasource.url=jdbc:postgresql://localhost:5432/example_db
spring.datasource.username=app_user
```

Spring Boot supports `.properties` and YAML configuration formats.

# 🗁 macOS and Apple Configuration Files

Apple operating systems use several configuration-related file formats.

| Extension | Description | Common Usage |
|---|---|---|
| `.plist` | Property List | Application and system preferences |
| `.entitlements` | Entitlements file | Application security capabilities |
| `.mobileconfig` | Configuration profile | Apple device management |
| `.xcconfig` | Xcode build configuration | Build settings |
| `.strings` | String resource file | Application localization |
| `.stringsdict` | String variation dictionary | Localized pluralization |

Example: `config.plist`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC
  "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>ApplicationName</key>
    <string>ExampleApp</string>

    <key>DebugMode</key>
    <true/>

    <key>Port</key>
    <integer>3000</integer>
</dict>
</plist>
```

Property lists can also use binary representations. Therefore, not every `.plist` file is necessarily plain text.

# 🗁 Linux System Configuration Files

Linux uses many configuration files to control system services, networking, users, security, and applications.

| Filename | Location | Purpose |
|---|---|---|
| `fstab` | `/etc/fstab` | Filesystem mount configuration |
| `hosts` | `/etc/hosts` | Local hostname resolution |
| `hostname` | `/etc/hostname` | System hostname |
| `resolv.conf` | `/etc/resolv.conf` | Resolver configuration |
| `passwd` | `/etc/passwd` | User account information |
| `group` | `/etc/group` | Group information |
| `sudoers` | `/etc/sudoers` | Sudo access policy |
| `sshd_config` | `/etc/ssh/sshd_config` | SSH server configuration |
| `sysctl.conf` | `/etc/sysctl.conf` | Kernel parameter configuration |
| `crontab` | `/etc/crontab` | System scheduled tasks |
| `environment` | `/etc/environment` | System-wide environment variables |

Many Linux configuration files do not have conventional extensions.

System configuration files should be edited with appropriate permissions and an understanding of the services that consume them.

# 🗁 Development Tool Configuration Files

Development tools use configuration files to define formatting, linting, testing, debugging, and project behavior.

| Filename | Purpose |
|---|---|
| `.editorconfig` | Editor behavior and coding conventions |
| `.prettierrc` | Prettier formatting configuration |
| `.prettierrc.json` | Prettier JSON configuration |
| `.eslintrc` | ESLint configuration in legacy formats |
| `eslint.config.js` | ESLint flat configuration |
| `eslint.config.mjs` | ESLint flat configuration using ES modules |
| `tsconfig.json` | TypeScript compiler configuration |
| `jsconfig.json` | JavaScript project configuration |
| `jest.config.js` | Jest testing configuration |
| `vitest.config.ts` | Vitest configuration |
| `playwright.config.ts` | Playwright testing configuration |
| `webpack.config.js` | Webpack build configuration |
| `vite.config.js` | Vite configuration |
| `vite.config.ts` | Vite TypeScript configuration |
| `next.config.js` | Next.js configuration |
| `next.config.ts` | Next.js TypeScript configuration |
| `babel.config.js` | Babel configuration |
| `.browserslistrc` | Browser compatibility targets |
| `.nvmrc` | Node.js version selection |
| `.npmrc` | npm configuration |
| `.yarnrc.yml` | Yarn configuration |
| `.pnpmfile.cjs` | pnpm hook configuration |

Configuration filenames and supported formats can change between tool versions. Always follow the documentation for the installed version.

# 🗁 Build System Configuration Files

Build systems use configuration files to define compilation, dependency management, packaging, and automation.

| Filename or Extension | Build System | Purpose |
|---|---|---|
| `Makefile` | GNU Make | Build automation |
| `CMakeLists.txt` | CMake | C and C++ build configuration |
| `meson.build` | Meson | Build definitions |
| `build.gradle` | Gradle | Groovy-based build configuration |
| `build.gradle.kts` | Gradle | Kotlin-based build configuration |
| `pom.xml` | Maven | Java project configuration |
| `settings.gradle` | Gradle | Project settings |
| `settings.gradle.kts` | Gradle | Kotlin-based project settings |
| `Cargo.toml` | Cargo | Rust package configuration |
| `pyproject.toml` | Python tools | Python project and build configuration |
| `setup.cfg` | Python tools | Configuration for supported Python tools |
| `tox.ini` | tox | Python testing environments |
| `requirements.txt` | pip | Python dependency list |
| `package.json` | npm and compatible tools | JavaScript project configuration |

Some of these files define dependencies or build behavior rather than general application settings.

# 🗁 Container and DevOps Configuration Files

Container platforms and DevOps tools rely heavily on configuration files.

| Filename or Extension | Tool | Purpose |
|---|---|---|
| `Dockerfile` | Docker | Container image build instructions |
| `.dockerignore` | Docker | Excludes files from build context |
| `compose.yaml` | Docker Compose | Multi-container application configuration |
| `docker-compose.yml` | Docker Compose | Alternative Compose filename |
| `.containerignore` | Compatible container tools | Build-context exclusions where supported |
| `Vagrantfile` | Vagrant | Development environment configuration |
| `Jenkinsfile` | Jenkins | Pipeline definition |
| `.gitlab-ci.yml` | GitLab CI/CD | Pipeline configuration |
| `azure-pipelines.yml` | Azure DevOps | Pipeline configuration |
| `bitbucket-pipelines.yml` | Bitbucket Pipelines | Pipeline configuration |
| `cloudbuild.yaml` | Google Cloud Build | Build pipeline configuration |
| `Taskfile.yml` | Task | Task automation |
| `ansible.cfg` | Ansible | Ansible configuration |
| `.ansible-lint` | ansible-lint | Ansible lint configuration |

Example: `compose.yaml`

```yaml
services:
  app:
    image: example-app:latest
    ports:
      - "3000:3000"
    environment:
      APP_ENV: development
    restart: unless-stopped
```

# 🗁 Infrastructure as Code Configuration Files

Infrastructure as Code tools define infrastructure using machine-readable configuration.

| Extension | Description | Common Usage |
|---|---|---|
| `.tf` | Terraform configuration | Infrastructure resources |
| `.tf.json` | Terraform JSON configuration | JSON-based Terraform definitions |
| `.tfvars` | Terraform variable values | Variable assignments |
| `.tfvars.json` | Terraform JSON variable values | JSON variable assignments |
| `.hcl` | HashiCorp Configuration Language | Infrastructure and tool configuration |
| `.nomad` | Nomad job specification | Workload scheduling |
| `.cue` | CUE configuration language | Data validation and configuration |
| `.bicep` | Azure Bicep | Azure infrastructure definitions |
| `.arm.json` | Azure Resource Manager template | Azure infrastructure deployment |

Example: `main.tf`

```hcl
terraform {
  required_version = ">= 1.0.0"
}

resource "local_file" "example" {
  filename = "example.txt"
  content  = "Hello from Terraform"
}
```

# 🗁 Configuration File Naming Conventions

Configuration filenames often follow conventions established by specific applications.

Examples:

```text
.env
.env.example
.gitignore
.gitattributes
.editorconfig
.prettierrc
.prettierrc.json
.eslintrc
eslint.config.js
tsconfig.json
package.json
pyproject.toml
Cargo.toml
Dockerfile
compose.yaml
Makefile
Jenkinsfile
```

A leading period is commonly used for hidden configuration files on Unix-like systems.

For example:

```bash
ls -la
```

The `-a` option displays hidden files, including filenames beginning with a period.

# 🗁 Configuration File Discovery

Configuration files can be located using command-line tools.

**Linux**

Find JSON files:

```bash
find . -type f -name "*.json"
```

Find YAML files:

```bash
find . -type f \( -name "*.yaml" -o -name "*.yml" \)
```

Find common configuration files:

```bash
find . -type f \( \
  -name "*.conf" -o \
  -name "*.cfg" -o \
  -name "*.ini" -o \
  -name "*.toml" -o \
  -name "*.properties" \
\)
```

Search for a configuration key:

```bash
grep -R "database" --include="*.conf" .
```

**Windows PowerShell**

Find JSON configuration files:

```powershell
Get-ChildItem -Path . -Recurse -Filter "*.json" -File
```

Find YAML configuration files:

```powershell
Get-ChildItem -Path . -Recurse -File |
    Where-Object { $_.Extension -in ".yaml", ".yml" }
```

Find configuration files by extension:

```powershell
Get-ChildItem -Path . -Recurse -File |
    Where-Object {
        $_.Extension -in ".json", ".yaml", ".yml", ".toml", ".ini", ".conf"
    }
```

# 🗁 Configuration Validation

Configuration files should be validated before applications consume them.

Common validation tools:

| Format | Validation Tool |
|---|---|
| JSON | `jq` |
| YAML | `yamllint` |
| TOML | `taplo` |
| XML | `xmllint` |
| Terraform | `terraform validate` |
| Docker Compose | `docker compose config` |
| Kubernetes | `kubectl apply --dry-run=client` |
| Ansible | `ansible-playbook --syntax-check` |

Validate JSON:

```bash
jq empty config.json
```

Validate YAML:

```bash
yamllint config.yaml
```

Validate XML:

```bash
xmllint --noout config.xml
```

Validate Terraform:

```bash
terraform validate
```

Validate Docker Compose configuration:

```bash
docker compose config
```

Validation checks syntax and, depending on the tool, some structural or semantic requirements. A valid configuration is not necessarily operationally correct.

# 🗁 Configuration Management Workflow

A typical configuration management workflow includes creating, validating, deploying, and maintaining configuration files.

```mermaid
flowchart TD
    A["Create Configuration"] --> B["Validate Syntax"]
    B --> C{"Valid?"}
    C -->|No| D["Fix Configuration"]
    D --> B
    C -->|Yes| E["Review and Test"]
    E --> F["Deploy Configuration"]
    F --> G["Monitor Application"]
    G --> H["Update When Required"]
    H --> A
```

# 🗁 Security Best Practices

Configuration files may contain sensitive information or settings that affect application security.

Follow these practices:

* Never commit passwords, private keys, or API tokens to public repositories.
* Keep production secrets in an appropriate secret-management system.
* Restrict access to sensitive configuration files.
* Avoid exposing internal infrastructure details unnecessarily.
* Validate configuration values before applying them.
* Review configuration changes before deployment.
* Use separate settings for development, testing, and production.
* Avoid hardcoding credentials in Docker images.
* Protect environment files such as `.env`.
* Back up important system configuration files.
* Use version control for non-secret configuration.
* Apply least-privilege permissions to services and configuration files.
* Avoid unsafe deserialization and insecure XML parser settings.
* Document configuration variables and their expected values.

# 🗁 Common Configuration File Mistakes

| Mistake | Explanation |
|---|---|
| Invalid JSON syntax | JSON does not allow trailing commas or comments |
| YAML indentation errors | Incorrect indentation can change the data structure |
| Mixing tabs and spaces in YAML | Tabs are not valid indentation characters in YAML |
| Exposing `.env` files | Environment files may contain secrets |
| Using unsupported configuration keys | Applications may ignore or reject unknown settings |
| Editing generated configuration manually | Changes may be overwritten by build tools |
| Using the wrong configuration format | A tool may expect JSON instead of YAML or another format |
| Assuming `.conf` has universal syntax | The format depends on the consuming application |
| Ignoring environment-specific settings | Development and production configurations may differ |
| Failing to validate before deployment | Invalid configuration can prevent services from starting |

# 🗁 Best Practices

* Select a configuration format appropriate for the application.
* Follow the conventions of the consuming software.
* Keep configuration files readable and consistently formatted.
* Separate application settings from source code.
* Use environment-specific configuration where appropriate.
* Keep secrets outside source-controlled configuration.
* Validate files automatically in CI/CD pipelines.
* Document required configuration variables.
* Avoid duplicating configuration values unnecessarily.
* Use version control to track configuration changes.
* Maintain backups of important system configurations.
* Test configuration changes before production deployment.

# 🗁 Official References

* [JSON Specification – RFC 8259](https://www.rfc-editor.org/rfc/rfc8259)
* [JSON Schema](https://json-schema.org/)
* [YAML Specification](https://yaml.org/spec/)
* [TOML Specification](https://toml.io/en/)
* [XML Specification – W3C](https://www.w3.org/TR/xml/)
* [Twelve-Factor App – Config](https://12factor.net/config)
* [Docker Compose Documentation](https://docs.docker.com/compose/)
* [Kubernetes Documentation](https://kubernetes.io/docs/concepts/configuration/)
* [Terraform Language Documentation](https://developer.hashicorp.com/terraform/language)
* [Ansible Configuration](https://docs.ansible.com/ansible/latest/reference_appendices/config.html)
* [Microsoft .NET Configuration](https://learn.microsoft.com/en-us/dotnet/core/extensions/configuration)
* [Python Packaging – pyproject.toml](https://packaging.python.org/en/latest/specifications/pyproject-toml/)
* [Node.js Documentation](https://nodejs.org/docs/latest/api/)
