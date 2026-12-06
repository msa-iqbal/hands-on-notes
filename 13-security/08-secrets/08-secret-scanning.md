# Secret Scanning

Secret scanning is the process of detecting sensitive credentials and confidential information exposed in source code, configuration files, repositories, build artifacts, container images, and other development environments.

Secrets such as API keys, database passwords, private keys, access tokens, and cloud credentials can accidentally enter source control through application code, configuration files, logs, or deployment scripts.

Secret scanning tools identify these exposures so developers and security teams can remove them, revoke compromised credentials, and prevent similar incidents.

Secret scanning is an important component of DevSecOps and secure software development.

# 🗁 Learning Objectives

After completing this document, you should understand:

* What secret scanning is and why it matters.
* Common secret exposure locations.
* Different types of secret-scanning techniques.
* Regular-expression and pattern-based detection.
* Entropy-based detection.
* Git history scanning.
* Pre-commit and pre-push scanning.
* CI/CD secret scanning.
* GitHub secret scanning.
* Popular secret-scanning tools.
* Custom secret-scanning scripts.
* False positives and validation.
* Secret exposure response and remediation.

# 🗁 What Is Secret Scanning?

Secret scanning is an automated or manual security process that searches files and development artifacts for sensitive information.

Example of an exposed API key:

```typescript
const API_KEY = "sk_live_example_secret";
```

Example of an exposed database password:

```env
DATABASE_URL=postgresql://admin:password123@db.example.com:5432/app
```

Example of an exposed private key:

```text
-----BEGIN PRIVATE KEY-----
...
-----END PRIVATE KEY-----
```

These examples illustrate credential patterns. Real production credentials must never be placed in source code or documentation.

Secret-scanning tools detect suspicious patterns and report their locations.

# 🗁 Why Secret Scanning Matters

Secrets can accidentally be exposed through:

* Public Git repositories.
* Private Git repositories with excessive access.
* Configuration files.
* Source code.
* Environment files.
* CI/CD pipeline definitions.
* Dockerfiles and container images.
* Infrastructure-as-code files.
* Build artifacts.
* Application logs.
* Documentation.
* Developer backups.

A leaked credential may provide access to:

* Databases.
* Cloud infrastructure.
* Third-party APIs.
* Payment services.
* Email platforms.
* Source-code hosting platforms.
* Production environments.

Secret scanning helps detect these exposures before they become larger security incidents.

# 🗁 Secret Scanning Workflow

A typical secret-scanning workflow includes detection, validation, remediation, and prevention.

```mermaid
flowchart TD
    A[Source Code or Artifact] --> B[Secret Scanner]
    B --> C[Pattern Detection]
    C --> D[Candidate Secret Found]
    D --> E[Validate Finding]
    E --> F{Confirmed Secret?}
    F -->|No| G[Mark as False Positive]
    F -->|Yes| H[Assess Exposure]
    H --> I[Revoke or Rotate Credential]
    I --> J[Remove Exposed Secret]
    J --> K[Prevent Future Exposure]
    K --> L[Document and Audit]
```

A scanner identifies possible secrets, but a finding still needs appropriate investigation.

# 🗁 Types of Secret Scanning

**Pattern-based scanning**

Pattern-based scanners search for known credential formats.

Examples:

* API key prefixes.
* Private-key headers.
* Cloud access key patterns.
* Database connection strings.
* OAuth client-secret formats.

Example:

```regex
-----BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY-----
```

This pattern detects common private-key headers.

Pattern-based detection is useful when credentials have recognizable structures.

**Entropy-based scanning**

Entropy-based scanning identifies strings that appear sufficiently random.

A generated API key may have high character randomness, while an ordinary variable name usually has low randomness.

Shannon entropy is commonly expressed as:

\[
H(X) = -\sum_{i=1}^{n} p(x_i)\log_2 p(x_i)
\]

Where:

* \(X\) represents the character distribution.
* \(p(x_i)\) represents the probability of a character.
* \(H(X)\) represents the entropy.

High entropy can indicate a generated secret, but it does not prove that a string is sensitive.

**Keyword-based scanning**

Search for names commonly associated with credentials.

Examples:

```text
password
secret
api_key
access_token
private_key
client_secret
```

Keyword scanning is simple but can generate false positives because these names also appear in documentation and tests.

**Structured detection**

Some scanners use contextual analysis and provider-specific verification to identify credential formats.

This can improve detection accuracy when a provider exposes a supported verification mechanism.

# 🗁 Common Secret Exposure Patterns

| Secret type | Common indicators |
|---|---|
| API key | `api_key`, `apikey`, provider-specific prefixes |
| Database password | `DATABASE_URL`, `DB_PASSWORD` |
| OAuth secret | `client_secret` |
| Access token | `access_token`, `bearer` |
| Private key | `BEGIN PRIVATE KEY` |
| Cloud credential | Provider-specific access-key patterns |
| SSH private key | `BEGIN OPENSSH PRIVATE KEY` |
| Webhook secret | `webhook_secret` |
| Encryption key | `encryption_key`, `master_key` |

Patterns vary by provider and credential format. A scanner should be updated as new credential types are introduced.

# 🗁 Scan Files with Regular Expressions

A simple Node.js script can detect suspicious credential patterns in files.

```typescript
import {
  readFile,
  readdir,
} from "node:fs/promises";

import path from "node:path";

const patterns = [
  {
    name: "Private key",
    regex: /-----BEGIN (?:RSA |EC |OPENSSH )?PRIVATE KEY-----/,
  },
  {
    name: "Possible API key",
    regex: /\b(?:api_key|apikey|client_secret)\s*[:=]\s*["'][^"']+["']/i,
  },
  {
    name: "Database password",
    regex: /\b(?:DB_PASSWORD|DATABASE_PASSWORD)\s*=\s*.+/i,
  },
];

const ignoredDirectories = new Set([
  "node_modules",
  ".git",
  "dist",
  "build",
]);

async function scanDirectory(
  directory: string
): Promise<void> {
  const entries = await readdir(directory, {
    withFileTypes: true,
  });

  for (const entry of entries) {
    const fullPath = path.join(
      directory,
      entry.name
    );

    if (entry.isDirectory()) {
      if (ignoredDirectories.has(entry.name)) {
        continue;
      }

      await scanDirectory(fullPath);
      continue;
    }

    if (!entry.isFile()) {
      continue;
    }

    try {
      const content = await readFile(
        fullPath,
        "utf8"
      );

      const lines = content.split(/\r?\n/);

      lines.forEach((line, index) => {
        for (const pattern of patterns) {
          if (pattern.regex.test(line)) {
            console.log(
              `${pattern.name}: ${fullPath}:${index + 1}`
            );
          }
        }
      });
    } catch {
      // Skip files that cannot be read as text.
    }
  }
}

await scanDirectory(".");
```

This is a basic educational scanner, not a production-grade secret detector.

Production scanners should handle binary files, large files, generated content, encoding, file exclusions, structured formats, and false-positive management.

Most importantly, scanners should report locations without printing the matched secret value.

# 🗁 Scan Git Repositories

Secrets may remain in Git history even after they are removed from the latest source files.

Consider:

```mermaid
flowchart TD
    A[Commit 1] --> B[Commit 2]
    B --> C[Commit 3]
    C --> D[Commit 4]
    B --> E[Credential Introduced]
    C --> F[Credential Still in History]
    D --> G[Credential Removed from Current File]
```

Deleting a secret from the latest commit does not remove it from previous commits.

A complete repository scan should examine:

* Current tracked files.
* Recent commits.
* All reachable Git history.
* Branches.
* Tags.
* Relevant pull-request changes.
* Repository configuration.

Tools such as Gitleaks and TruffleHog can scan Git repositories and their history.

# 🗁 Scan with Gitleaks

Gitleaks is an open-source tool for detecting secrets in source code and Git repositories.

Official documentation:

<https://github.com/gitleaks/gitleaks>

Install using a supported package manager or release binary.

Scan the current working directory:

```bash
gitleaks dir .
```

Scan Git history:

```bash
gitleaks git .
```

Generate a report:

```bash
gitleaks git . \
  --report-format json \
  --report-path gitleaks-report.json
```

Use a protected location for reports because some scanner outputs may contain sensitive match details.

Gitleaks supports configurable detection rules and allowlists.

# 🗁 Scan with TruffleHog

TruffleHog detects secrets in repositories and other supported sources.

Official documentation:

<https://github.com/trufflesecurity/trufflehog>

Scan a local Git repository:

```bash
trufflehog git file://.
```

Scan a remote Git repository:

```bash
trufflehog git https://github.com/example/project.git
```

TruffleHog supports multiple detector types and can perform credential verification for supported providers.

Verification should be performed only against credentials and systems you are authorized to assess.

# 🗁 Scan with detect-secrets

`detect-secrets` is an open-source tool that helps identify secrets in source code.

Official repository:

<https://github.com/Yelp/detect-secrets>

Install:

```bash
pip install detect-secrets
```

Create a baseline:

```bash
detect-secrets scan > .secrets.baseline
```

Audit findings:

```bash
detect-secrets audit .secrets.baseline
```

A baseline can help teams distinguish existing findings from newly introduced potential secrets.

It should be reviewed regularly because ignored findings may become relevant later.

# 🗁 Pre-Commit Secret Scanning

Pre-commit scanning checks staged changes before a Git commit is created.

This helps prevent accidental credential commits at the developer workstation.

A common workflow:

```mermaid
flowchart TD
    A[Developer Edits Code] --> B[Stage Changes]
    B --> C[Git Commit]
    C --> D[Pre-Commit Hook]
    D --> E[Secret Scanner]
    E --> F{Secret Found?}
    F -->|No| G[Commit Allowed]
    F -->|Yes| H[Commit Blocked]
    H --> I[Developer Remediates]
    I --> B
```

Example `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.24.2
    hooks:
      - id: gitleaks
```

Use a currently supported release and verify the hook configuration against the installed version of Gitleaks.

Install pre-commit:

```bash
pip install pre-commit
```

Install the Git hooks:

```bash
pre-commit install
```

Run all configured checks:

```bash
pre-commit run --all-files
```

Pre-commit hooks improve prevention but are not a substitute for centralized scanning. Developers can bypass local hooks, and credentials may enter repositories through other workflows.

# 🗁 Scan in CI/CD Pipelines

CI/CD scanning checks source code and changes before they are merged or deployed.

Example GitHub Actions workflow:

```yaml
name: Secret Scanning

on:
  pull_request:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  secret-scan:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Run Gitleaks
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

Pin third-party actions to reviewed commit SHAs in security-sensitive production workflows, and follow the action's current documentation for required permissions and configuration.

A pipeline should fail when a confirmed new secret is detected, subject to a controlled exception process.

# 🗁 GitHub Secret Scanning

GitHub provides secret-scanning capabilities for supported repositories and plans.

Secret scanning can identify credentials committed to repositories using provider-specific patterns and custom patterns where supported.

Typical capabilities include:

* Detecting supported credential formats.
* Scanning repository content.
* Generating security alerts.
* Push protection for supported credentials.
* Custom pattern detection.
* Integration with supported credential providers.

Push protection can help prevent supported secrets from being committed in the first place.

Documentation:

<https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning>

Secret scanning availability and features depend on repository visibility, organization settings, and plan eligibility.

# 🗁 Scan Container Images

Secrets may enter container images through:

* Dockerfile instructions.
* Build arguments.
* Copied configuration files.
* Environment variables baked into image metadata.
* Build artifacts.
* Application source files.

Example of an unsafe Dockerfile:

```dockerfile
FROM node:22

ENV API_SECRET=production-secret

COPY . .
```

Even if the application removes the environment variable later, the secret may remain in image metadata or image layers.

Use image-scanning tools to detect exposed credentials.

Possible tools include:

* Trivy.
* Gitleaks.
* TruffleHog.
* Other container-security scanners.

For example:

```bash
trivy image example-api:latest
```

Verify the enabled scanner capabilities and configuration. A general vulnerability scan does not necessarily perform comprehensive secret scanning.

# 🗁 Scan Infrastructure-as-Code Files

Infrastructure-as-code repositories may contain sensitive credentials.

Examples:

* Terraform files.
* Kubernetes manifests.
* Docker Compose files.
* Ansible playbooks.
* Cloud deployment templates.

Unsafe Terraform example:

```hcl
provider "example" {
  api_token = "production-secret"
}
```

Use secret references and runtime identity mechanisms instead of embedding credentials.

Scan infrastructure files as part of the same security pipeline used for application source code.

# 🗁 False Positives

A false positive occurs when a scanner identifies a value as a possible secret even though it is not a usable credential.

Examples:

```typescript
const password = "example-password";
```

```typescript
const apiKey = "YOUR_API_KEY_HERE";
```

These values may be documentation placeholders or test fixtures.

Common false-positive sources include:

* Example credentials.
* Documentation.
* Unit tests.
* Generated files.
* Random identifiers.
* Public identifiers.
* High-entropy non-secret data.

Do not automatically ignore every finding that looks like a placeholder.

Review the context and determine whether the value could grant access to a real system.

# 🗁 Manage Scanner Allowlist Rules

Allowlist rules suppress known, reviewed findings.

Example conceptual configuration:

```toml
[allowlist]
description = "Approved documentation examples"

paths = [
  '''docs/examples/'''
]

regexes = [
  '''YOUR_API_KEY_HERE'''
]
```

This is an illustrative configuration. Validate the syntax and supported fields against the scanner version in use.

Best practices:

* Keep allowlists narrow.
* Explain why each exception exists.
* Review exceptions periodically.
* Avoid broad repository-wide exclusions.
* Never use allowlists to hide confirmed production credentials.

# 🗁 Verify Secret Findings

A scanner finding should be evaluated carefully.

A verification process should consider:

1. Credential type.
2. File and repository location.
3. Whether the value is real or a placeholder.
4. Associated service or provider.
5. Whether the credential is still active.
6. Its permissions and scope.
7. Potential exposure duration.
8. Whether unauthorized access occurred.

Do not test an unknown credential by attempting to access unrelated systems.

Use authorized provider verification mechanisms or contact the credential owner.

# 🗁 Respond to Exposed Secrets

If a valid secret is discovered, removing it from source code is not enough.

Follow an incident-response process:

1. Identify the credential and its owner.
2. Determine where it was exposed.
3. Assess its permissions and potential impact.
4. Revoke or rotate the credential.
5. Update all authorized consumers.
6. Review authentication and access logs.
7. Remove exposed copies where possible.
8. Clean repository history when appropriate.
9. Verify that the old credential is invalid.
10. Document the incident and preventive actions.

Prioritize credential revocation over repository-history cleanup.

A credential may already have been copied or accessed before the history is rewritten.

# 🗁 Integrate Secret Scanning into DevSecOps

Secret scanning should operate at multiple stages of the development lifecycle.

```mermaid
flowchart TD
    A[Developer Workstation] --> B[Pre-Commit Scanning]
    B --> C[Git Repository]
    C --> D[Pull Request Scanning]
    D --> E[CI/CD Scanning]
    E --> F[Build Artifacts]
    F --> G[Container Image Scanning]
    G --> H[Deployment]
    H --> I[Runtime Monitoring]
    I --> J[Security Alerts]
```

A layered approach reduces reliance on a single detection mechanism.

Recommended scanning points:

* Developer workstations.
* Pre-commit hooks.
* Pull requests.
* Main repository branches.
* Git history.
* CI/CD pipelines.
* Container images.
* Infrastructure-as-code repositories.
* Build artifacts.

# 🗁 Common Secret Scanning Limitations

| Limitation | Explanation | Improvement |
|---|---|---|
| Unknown credential formats | Pattern is not recognized | Add custom detection rules |
| Encoded secrets | Credentials are transformed | Use contextual and decoding-aware detection |
| Encrypted secrets | Plaintext is unavailable to the scanner | Scan before encryption and control decryption |
| False positives | Non-secret values are flagged | Review and maintain narrow allowlists |
| Git history omissions | Scanner checks only current files | Scan complete relevant history |
| Binary files | Text-based scanning may miss content | Use tools with binary-aware support |
| Generated artifacts | Credentials appear during builds | Scan artifacts and build outputs |
| Hook bypass | Local checks can be skipped | Enforce CI/CD scanning |
| Private repository exposure | Excessive internal access | Apply repository access controls |
| Scanner reports leak values | Findings expose credentials again | Protect and redact scan reports |

# 🗁 Secret Scanning Best Practices

**Detection**

* Scan source code and configuration files.
* Scan complete Git history where appropriate.
* Scan pull requests and commits.
* Scan infrastructure-as-code files.
* Scan container images and build artifacts.
* Use multiple detection strategies.

**Prevention**

* Install pre-commit hooks.
* Enable repository push protection where supported.
* Integrate scanning into CI/CD.
* Use secret managers.
* Keep credentials out of source control.
* Use short-lived credentials where practical.

**Remediation**

* Revoke or rotate confirmed exposed credentials.
* Review access logs.
* Remove exposed copies.
* Clean repository history when appropriate.
* Verify that old credentials are invalid.
* Document security incidents.

**Maintenance**

* Update scanner versions.
* Maintain detection rules.
* Review allowlists.
* Protect scan reports.
* Monitor scan failures.
* Audit secret-scanning coverage.

# 🗁 Secret Scanning Checklist

* [ ] Select a secret-scanning tool.
* [ ] Scan the current source tree.
* [ ] Scan Git history.
* [ ] Scan configuration files.
* [ ] Scan infrastructure-as-code files.
* [ ] Configure pre-commit scanning.
* [ ] Integrate scanning into CI/CD.
* [ ] Enable repository push protection where available.
* [ ] Scan container images and build artifacts.
* [ ] Configure custom detection patterns when needed.
* [ ] Review false positives.
* [ ] Maintain narrow allowlist rules.
* [ ] Protect scanner reports.
* [ ] Define a credential exposure response procedure.
* [ ] Monitor scanning coverage and failures.

# 🗁 Summary

Secret scanning identifies credentials accidentally exposed in source code, repositories, configuration files, infrastructure definitions, container images, and build artifacts.

Effective secret scanning combines pattern-based detection, entropy analysis, Git history inspection, pre-commit hooks, CI/CD enforcement, and repository-level protections.

A scanner finding must be validated, and confirmed exposed credentials must be revoked or rotated. Removing a credential from a file or Git history does not invalidate the credential itself.

Integrating secret scanning throughout the software development lifecycle helps prevent accidental exposure and strengthens an organization's overall secrets-management strategy.

# 🗁 References

* [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
* [Gitleaks Documentation](https://github.com/gitleaks/gitleaks)
* [TruffleHog Documentation](https://github.com/trufflesecurity/trufflehog)
* [detect-secrets Documentation](https://github.com/Yelp/detect-secrets)
* [GitHub Secret Scanning](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning)
* [GitHub Push Protection](https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection)
* [Pre-Commit Documentation](https://pre-commit.com/)
* [Trivy Documentation](https://trivy.dev/latest/)
* [OWASP DevSecOps Guideline](https://owasp.org/www-project-devsecops-guideline/)
