# Dependency Scanning

Dependency scanning is the process of identifying known vulnerabilities, outdated components, malicious packages, and security risks in the external libraries and packages used by an application.

Modern applications rarely operate without third-party dependencies. A web application may depend on hundreds or thousands of packages, each introducing potential security risks.

Dependency scanning helps development teams detect these risks before vulnerable software reaches production.

# 🗁 Understanding Software Dependencies

### 🖆 What Is a Dependency?

A dependency is an external library, package, framework, or component that an application requires to function.

For example, a Node.js application might depend on:

```json
{
  "dependencies": {
    "express": "^4.21.0",
    "jsonwebtoken": "^9.0.0",
    "pg": "^8.13.0"
  },
  "devDependencies": {
    "typescript": "^5.7.0",
    "eslint": "^9.0.0"
  }
}
```

These dependencies provide functionality without requiring developers to implement everything from scratch.

### 🖆 Types of Dependencies

| Type | Description | Example |
|---|---|---|
| Direct dependency | Explicitly declared by an application | Express |
| Transitive dependency | Required by another dependency | A package used internally by Express |
| Development dependency | Used during development or building | ESLint |
| Runtime dependency | Required when the application executes | Database driver |
| Optional dependency | Installed or used only under certain conditions | Platform-specific package |
| Peer dependency | Expected to be provided by a consuming package | React plugin dependency |

### 🖆 Dependency Tree

Dependencies form a hierarchy because packages can depend on other packages.

```mermaid
flowchart TD
    A["Application"] --> B["Express"]
    A --> C["JSON Web Token"]
    A --> D["PostgreSQL Driver"]
    B --> E["Router Package"]
    B --> F["HTTP Utility"]
    E --> G["Path Utility"]
```

A vulnerability in a transitive dependency can affect an application even when the application does not directly use that package.

### 🖆 Why Dependency Scanning Matters

Dependency scanning helps identify:

* Known security vulnerabilities.
* Outdated packages.
* Vulnerable transitive dependencies.
* Malicious or suspicious packages.
* License compliance issues.
* Unsupported software components.
* Risky dependency versions.

Without scanning, vulnerable components may remain unnoticed throughout the software lifecycle.

# 🗁 Common Dependency Vulnerabilities

### 🖆 Known Vulnerabilities

A known vulnerability is a publicly documented security weakness affecting a particular software component or version.

Examples include:

* Remote code execution.
* SQL injection.
* Cross-site scripting.
* Authentication bypass.
* Denial of service.
* Arbitrary file access.
* Privilege escalation.

Security advisories often identify affected versions and provide fixed versions or mitigations.

### 🖆 CVE

CVE stands for Common Vulnerabilities and Exposures.

It provides standardized identifiers for publicly disclosed security vulnerabilities.

Example:

```text
CVE-2021-44228
```

This identifier refers to the critical Log4Shell vulnerability in Apache Log4j.

CVE identifiers help security tools, developers, and organizations refer to the same vulnerability consistently.

### 🖆 CVSS

CVSS stands for Common Vulnerability Scoring System.

It provides a standardized method for evaluating vulnerability severity.

A CVSS score ranges from 0.0 to 10.0.

| Score | Severity |
|---|---|
| 0.0 | None |
| 0.1–3.9 | Low |
| 4.0–6.9 | Medium |
| 7.0–8.9 | High |
| 9.0–10.0 | Critical |

A severity score is useful for prioritization, but actual remediation priority should also consider exploitability, application exposure, and business impact.

### 🖆 Vulnerability Databases

Dependency scanners use vulnerability information from sources such as:

* <Entity value="National Vulnerability Database (NVD)" category="organization" disambig="U.S. government vulnerability database"/>.
* <Entity value="GitHub Advisory Database" category="software" disambig="Database of security advisories for software dependencies"/>.
* <Entity value="OSV" category="software" disambig="Open Source Vulnerabilities database"/>.
* <Entity value="CVE Program" category="organization" disambig="Common Vulnerabilities and Exposures identification program"/>.

These sources provide information about affected packages, versions, severity, and remediation.

# 🗁 Software Composition Analysis (SCA)

### 🖆 What Is SCA?

Software Composition Analysis is the process of examining an application's third-party components to identify security, licensing, and dependency-related risks.

SCA tools analyze dependency manifests, lockfiles, source repositories, and sometimes built artifacts.

Common files analyzed include:

| Ecosystem | Dependency Files |
|---|---|
| Node.js | `package.json`, `package-lock.json` |
| Python | `requirements.txt`, `poetry.lock` |
| PHP | `composer.json`, `composer.lock` |
| Java | `pom.xml`, Gradle lockfiles |
| Ruby | `Gemfile`, `Gemfile.lock` |
| .NET | `.csproj`, `packages.lock.json` |
| Rust | `Cargo.toml`, `Cargo.lock` |
| Go | `go.mod`, `go.sum` |

### 🖆 How SCA Works

```mermaid
flowchart TD
    A["Source Repository"] --> B["Dependency Discovery"]
    B --> C["Package Identification"]
    C --> D["Version Analysis"]
    D --> E["Vulnerability Database Lookup"]
    E --> F["Risk Evaluation"]
    F --> G["Security Report"]
    G --> H["Remediation"]
```

### 🖆 SCA Capabilities

A typical SCA solution can provide:

* Dependency inventory.
* Known vulnerability detection.
* Transitive dependency analysis.
* License identification.
* Dependency upgrade recommendations.
* Policy enforcement.
* Continuous monitoring.

SCA is an important component of application security, but it does not replace source-code security testing or runtime security monitoring.

# 🗁 Dependency Scanning Tools

### 🖆 npm Audit

`npm audit` checks Node.js project dependencies against known security advisories.

Run:

```bash
npm audit
```

Generate a JSON report:

```bash
npm audit --json > audit-report.json
```

Attempt compatible automatic fixes:

```bash
npm audit fix
```

For potentially breaking dependency updates:

```bash
npm audit fix --force
```

The `--force` option can introduce breaking changes and should not be used without reviewing the resulting dependency changes.

### 🖆 npm Audit Levels

You can control the minimum severity reported as a failure.

```bash
npm audit --audit-level=high
```

Supported severity levels include:

* low
* moderate
* high
* critical

Example:

```bash
npm audit --audit-level=critical
```

This can be useful in CI/CD pipelines where selected vulnerability severities should block a build.

### 🖆 Snyk

<Entity value="Snyk" category="software" disambig="Developer security platform for application dependencies, code, containers, and infrastructure"/> provides dependency vulnerability scanning and remediation guidance.

Example:

```bash
npm install -g snyk
```

Authenticate:

```bash
snyk auth
```

Scan a project:

```bash
snyk test
```

Monitor a project:

```bash
snyk monitor
```

The `snyk test` command checks dependencies against known vulnerability information.

The `snyk monitor` command submits a dependency snapshot for ongoing monitoring.

### 🖆 OWASP Dependency-Check

<Entity value="OWASP Dependency-Check" category="software" disambig="Open-source software composition analysis vulnerability scanner"/> identifies project dependencies and checks them against known vulnerability information.

Example using the CLI:

```bash
dependency-check.sh \
  --project "My Application" \
  --scan . \
  --format HTML \
  --out reports
```

This generates an HTML report in the specified output directory.

It supports multiple programming languages and build ecosystems, although detection quality depends on available component metadata and ecosystem support.

### 🖆 Trivy

<Entity value="Trivy" category="software" disambig="Open-source vulnerability and security scanner for software artifacts and infrastructure"/> can scan repositories, container images, and filesystem contents.

Scan a repository:

```bash
trivy fs .
```

Scan dependency vulnerabilities:

```bash
trivy fs \
  --scanners vuln \
  .
```

Scan a container image:

```bash
trivy image myapp:1.0.0
```

Generate a JSON report:

```bash
trivy fs \
  --format json \
  --output trivy-report.json \
  .
```

### 🖆 Dependabot

<Entity value="Dependabot" category="software" disambig="GitHub dependency update and security alert automation"/> helps identify vulnerable dependencies and create update pull requests.

It supports:

* Dependency vulnerability alerts.
* Automated security updates.
* Version update pull requests.
* Dependency update configuration.

Example configuration:

```yaml
version: 2

updates:
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly

  - package-ecosystem: docker
    directory: /
    schedule:
      interval: weekly

  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```

Save this file as:

```text
.github/dependabot.yml
```

Dependabot can help maintain dependencies, but generated updates should still be reviewed and tested.

# 🗁 Dependency Scanning in CI/CD

### 🖆 Why Scan During CI/CD?

Scanning dependencies during CI/CD allows teams to identify vulnerabilities before releasing an application.

A pipeline can automatically:

1. Check out source code.
2. Install dependencies.
3. Analyze dependency manifests and lockfiles.
4. Query vulnerability databases.
5. Generate a security report.
6. Apply security policies.
7. Continue or fail the pipeline.

### 🖆 CI/CD Integration Workflow

```mermaid
flowchart TD
    A["Code Push"] --> B["Checkout Repository"]
    B --> C["Install Dependencies"]
    C --> D["Run Dependency Scanner"]
    D --> E["Evaluate Vulnerabilities"]
    E --> F{"Policy Passed?"}
    F -->|Yes| G["Continue Build"]
    F -->|No| H["Fail Pipeline"]
    G --> I["Package Application"]
    I --> J["Deploy"]
```

### 🖆 GitHub Actions with npm Audit

Example workflow:

```yaml
name: Dependency Security

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

permissions:
  contents: read

jobs:
  dependency-scan:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Run Dependency Audit
        run: npm audit --audit-level=high
```

This workflow:

* Runs when code is pushed to `main`.
* Runs for pull requests targeting `main`.
* Installs dependencies from the lockfile.
* Performs an npm security audit.
* Fails the job when vulnerabilities meet or exceed the configured severity threshold.

### 🖆 GitHub Actions with Trivy

Example:

```yaml
name: Dependency Scanning

on:
  push:
    branches:
      - main
  pull_request:

permissions:
  contents: read

jobs:
  scan:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Run Trivy Filesystem Scan
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: fs
          scan-ref: .
          scanners: vuln
          severity: HIGH,CRITICAL
          exit-code: "1"
```

For production workflows, pin third-party actions to verified full commit SHAs instead of relying on mutable references such as `@master`.

### 🖆 GitLab CI/CD Dependency Scanning

GitLab provides dependency scanning capabilities through its security features and supported scanning templates or analyzers.

A conceptual pipeline structure:

```yaml
stages:
  - install
  - security
  - build
  - deploy

install:
  stage: install
  script:
    - npm ci

dependency_scan:
  stage: security
  script:
    - npm audit --audit-level=high

build:
  stage: build
  script:
    - npm run build
  needs:
    - dependency_scan

deploy:
  stage: deploy
  script:
    - ./deploy.sh
  needs:
    - build
```

This example uses `npm audit` as the scanner rather than GitLab's dedicated dependency scanning analyzer.

# 🗁 Dependency Lockfiles

### 🖆 What Is a Lockfile?

A lockfile records the exact dependency versions resolved for a project.

For example:

```text
package.json
package-lock.json
```

The manifest describes dependency requirements, while the lockfile records the resolved dependency tree.

### 🖆 Why Lockfiles Matter

Lockfiles improve:

* Reproducible installations.
* Dependency consistency.
* Vulnerability investigation.
* Version traceability.
* CI/CD reliability.

For Node.js applications, use:

```bash
npm ci
```

This installs dependencies according to the lockfile and is generally preferable to `npm install` in automated CI environments.

### 🖆 Dependency Pinning

A project can use exact dependency versions to reduce unexpected changes.

Example:

```json
{
  "dependencies": {
    "express": "4.21.2"
  }
}
```

Version pinning improves predictability but does not automatically guarantee security.

Pinned dependencies still require vulnerability monitoring and updates.

### 🖆 Transitive Dependency Risks

An application may depend on a package that indirectly includes vulnerable dependencies.

Example:

```mermaid
flowchart TD
    A["Application"] --> B["Framework"]
    B --> C["Utility Library"]
    C --> D["Vulnerable Package"]
```

The application may be affected even if the vulnerable package never appears in its own manifest.

A scanner should analyze the resolved dependency tree rather than only direct dependencies.

# 🗁 Vulnerability Prioritization

### 🖆 Not Every Vulnerability Has Equal Risk

A scanner may report dozens or hundreds of vulnerabilities.

Teams need a consistent method to decide which findings should be fixed first.

Consider:

* CVSS severity.
* Exploit availability.
* Whether the vulnerable code is reachable.
* Whether the application is internet-facing.
* Required privileges.
* Available mitigations.
* Business impact.

### 🖆 Vulnerability Prioritization Matrix

| Severity | Example Response |
|---|---|
| Critical | Immediate investigation and remediation |
| High | Prioritize rapid remediation |
| Medium | Schedule remediation based on exposure |
| Low | Track and address through maintenance |

A vulnerability's practical risk depends on context, not severity alone.

### 🖆 Exploitability and Reachability

A vulnerable dependency does not necessarily mean the vulnerable code path is reachable in the application.

For example, a library may contain a vulnerable file-processing function that an application never invokes.

Reachability analysis can help identify whether vulnerable functions are actually used.

However, unreachable code should not automatically be treated as harmless. Future changes, configuration differences, or indirect execution may expose it.

# 🗁 Dependency Remediation

### 🖆 Update Vulnerable Dependencies

The preferred remediation is usually upgrading to a fixed version.

Example:

```bash
npm update express
```

For a specific version:

```bash
npm install express@4.21.2
```

Review the release notes and compatibility requirements before applying updates.

### 🖆 Replace Vulnerable Dependencies

If a dependency is abandoned or has no suitable fix, consider replacing it with a maintained alternative.

Evaluate:

* Maintenance activity.
* Security history.
* Community adoption.
* Compatibility.
* License.
* Migration effort.

### 🖆 Remove Unused Dependencies

Unused packages increase the application's dependency footprint.

List installed dependencies:

```bash
npm ls --depth=0
```

Remove an unused package:

```bash
npm uninstall package-name
```

Reducing unnecessary dependencies also reduces the number of components that require security monitoring.

### 🖆 Temporary Mitigation

Sometimes a fixed dependency version is not immediately available.

Temporary mitigations may include:

* Disabling an affected feature.
* Restricting access to vulnerable functionality.
* Applying a vendor-provided workaround.
* Blocking affected network paths.
* Isolating the affected service.

Temporary mitigations should be documented and tracked until a permanent fix is available.

# 🗁 False Positives and Suppression

### 🖆 What Is a False Positive?

A false positive is a security finding that does not represent an actual vulnerability in the assessed context.

Possible causes include:

* Incorrect package identification.
* Inaccurate version detection.
* Vulnerability database mapping errors.
* Platform-specific conditions.
* Unreachable vulnerable functionality.

### 🖆 Handling False Positives

A disciplined process should:

1. Identify the reported package.
2. Confirm its exact version.
3. Review the vulnerability advisory.
4. Examine the application's usage.
5. Determine whether the finding is applicable.
6. Document the evidence.
7. Apply a narrowly scoped exception if justified.

### 🖆 Suppression Best Practices

Avoid suppressing findings simply to make a pipeline pass.

Each suppression should include:

* A clear reason.
* Supporting evidence.
* An owner.
* An expiration or review date.
* An appropriate approval.

# 🗁 Dependency Security Best Practices

### 🖆 Maintain Dependencies

* Update dependencies regularly.
* Remove unused packages.
* Prefer actively maintained libraries.
* Review package release notes.
* Monitor security advisories.

### 🖆 Secure Dependency Installation

* Use lockfiles.
* Use trusted package registries.
* Verify package integrity.
* Restrict installation scripts when appropriate.
* Avoid downloading dependencies from untrusted sources.

### 🖆 Integrate Automated Scanning

* Scan dependencies on pull requests.
* Scan production release candidates.
* Generate machine-readable reports.
* Define severity thresholds.
* Track unresolved findings.

### 🖆 Protect the Software Supply Chain

* Use dependency provenance where available.
* Generate SBOMs.
* Pin critical build dependencies.
* Review third-party CI/CD actions.
* Monitor transitive dependencies.
* Restrict package publishing permissions.

# 🗁 Practical Exercises

### 🖆 Exercise: npm Audit

1. Create a Node.js application.
2. Install several dependencies.
3. Generate a lockfile.
4. Run `npm audit`.
5. Inspect reported vulnerabilities.
6. Upgrade affected dependencies.
7. Run the audit again.
8. Record the results.

### 🖆 Exercise: Trivy Scanning

1. Install Trivy.
2. Open an existing project.
3. Run a filesystem scan.
4. Filter high and critical vulnerabilities.
5. Generate a JSON report.
6. Identify vulnerable packages.
7. Apply available updates.
8. Repeat the scan.

### 🖆 Exercise: GitHub Actions Integration

1. Create a GitHub repository.
2. Add a Node.js application.
3. Create a dependency scanning workflow.
4. Run `npm ci`.
5. Execute `npm audit`.
6. Configure a severity threshold.
7. Introduce a test vulnerability in a controlled environment.
8. Verify that the pipeline fails when the threshold is exceeded.

### 🖆 Exercise: Dependency Inventory

1. Generate an SBOM using Syft.
2. Inspect direct and transitive dependencies.
3. Identify outdated components.
4. Compare package versions against vulnerability advisories.
5. Document remediation recommendations.
6. Store the SBOM alongside the release artifact.

### 🖆 Exercise: Dependency Update Automation

1. Configure Dependabot.
2. Enable weekly dependency updates.
3. Review generated pull requests.
4. Execute automated tests.
5. Review vulnerability information.
6. Merge a verified dependency update.
7. Confirm that the lockfile is updated.

# 🗁 Key Takeaways

* Dependency scanning identifies vulnerabilities and risks in third-party software components.
* Direct and transitive dependencies both require security analysis.
* CVE identifiers and CVSS scores help describe and prioritize vulnerabilities.
* Software Composition Analysis examines dependencies, licenses, and component risks.
* Tools such as npm audit, Snyk, Trivy, OWASP Dependency-Check, and Dependabot support dependency security.
* Lockfiles improve dependency consistency and reproducibility.
* Dependency scanning should be integrated into CI/CD pipelines.
* Vulnerability remediation generally involves upgrading, replacing, or removing affected packages.
* False positives should be investigated and documented rather than blindly suppressed.
* SBOMs provide visibility into application dependencies.
* Continuous dependency monitoring helps organizations respond to newly disclosed vulnerabilities.
