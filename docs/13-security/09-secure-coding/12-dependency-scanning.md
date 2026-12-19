# Dependency Scanning

Dependency scanning is the process of identifying and evaluating third-party libraries, frameworks, packages, and other external components used by an application to detect known security vulnerabilities, outdated versions, licensing issues, and supply-chain risks.

It is an essential part of **Software Composition Analysis (SCA)**, which helps development teams understand the security and compliance posture of their software dependencies.

Modern applications rarely consist entirely of custom code. A Node.js application, for example, may depend on hundreds or thousands of transitive packages. A vulnerability in a single deeply nested dependency can affect the entire application.

Dependency scanning helps identify these risks before they reach production.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What dependency scanning and Software Composition Analysis mean.
* The difference between direct and transitive dependencies.
* How vulnerability databases and CVEs work.
* How to scan Node.js dependencies using npm.
* How to integrate automated scanning into CI/CD pipelines.
* How to evaluate and remediate dependency vulnerabilities.
* How Software Bills of Materials (SBOMs) support software supply-chain security.
* How to manage dependency-related risks throughout the development lifecycle.

# 🗁 What Is Dependency Scanning?

Dependency scanning analyzes the external components used by an application and compares their package names and versions against known vulnerability databases and security advisories.

A scanner typically performs the following operations:

1. Identifies dependencies from package manifests and lockfiles.
2. Determines the installed package versions.
3. Checks packages against vulnerability databases.
4. Evaluates vulnerability severity and available remediation.
5. Reports affected packages and recommended updates.
6. Integrates findings into development and deployment workflows.

For example, suppose an application uses the following dependency:

```json
{
  "dependencies": {
    "example-library": "1.2.0"
  }
}
```

A vulnerability database reports that versions before `1.2.5` contain a security issue.

A dependency scanner can identify the affected version and recommend upgrading to a patched release.

The scanner does not necessarily determine whether the vulnerable code is reachable or exploitable in the application's actual execution environment. That requires additional analysis.

# 🗁 Software Composition Analysis (SCA)

Software Composition Analysis is a broader security practice for identifying, analyzing, and managing third-party and open-source components.

Dependency scanning is one of its primary capabilities.

SCA tools may evaluate:

* Known security vulnerabilities.
* Direct and transitive dependencies.
* Package versions and update availability.
* Open-source license compliance.
* Dependency provenance.
* Known malicious packages.
* Software supply-chain risks.
* Component inventory and SBOM information.

SCA helps organizations understand which external components are included in their software and what risks those components introduce.

# 🗁 Types of Dependencies

Understanding dependency categories is important because different dependencies introduce different risks.

### 🖆 Direct Dependencies

Direct dependencies are packages explicitly declared by an application.

Example:

```json
{
  "dependencies": {
    "express": "^5.0.0",
    "jsonwebtoken": "^9.0.0",
    "mongoose": "^8.0.0"
  }
}
```

These packages are directly required by the application.

### 🖆 Transitive Dependencies

Transitive dependencies are packages required by other dependencies.

For example:

```text
Application
│
├── express
│   ├── accepts
│   ├── body-parser
│   │   └── raw-body
│   └── cookie
│
└── mongoose
    ├── mongodb
    └── mpath
```

The application directly depends on Express and Mongoose, but those packages introduce additional dependencies.

A vulnerability in a transitive dependency can affect the application even when the application does not import that package directly.

This is why scanning only direct dependencies is insufficient.

### 🖆 Production Dependencies

Production dependencies are packages required when the application runs.

They are generally declared under:

```json
{
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

Examples include:

* Web frameworks.
* Database drivers.
* Authentication libraries.
* Runtime validation libraries.
* Logging libraries.

Vulnerabilities in production dependencies can directly affect deployed applications.

### 🖆 Development Dependencies

Development dependencies support development, testing, building, and code quality activities.

They are generally declared under:

```json
{
  "devDependencies": {
    "typescript": "^5.0.0",
    "eslint": "^9.0.0",
    "vitest": "^3.0.0"
  }
}
```

Examples include:

* Testing frameworks.
* Linters.
* Formatters.
* Build tools.
* Development servers.
* TypeScript tooling.

Development dependencies are not necessarily included in the production runtime, but they still introduce risks.

For example, a compromised build tool could execute malicious code during a CI/CD build.

Never assume development dependencies are harmless simply because they are not deployed.

# 🗁 Dependency Manifests and Lockfiles

Package manifests and lockfiles provide important information to dependency scanners.

### 🖆 package.json

The `package.json` file describes an application's declared dependencies.

Example:

```json
{
  "name": "secure-api",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "node dist/server.js",
    "build": "tsc",
    "test": "vitest run",
    "security:audit": "npm audit"
  },
  "dependencies": {
    "express": "^5.0.0"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "vitest": "^3.0.0"
  }
}
```

Version ranges describe which package versions the package manager may consider acceptable.

### 🖆 package-lock.json

The `package-lock.json` file records the resolved dependency tree, including specific package versions and integrity information.

Example:

```json
{
  "name": "secure-api",
  "lockfileVersion": 3,
  "packages": {
    "": {
      "dependencies": {
        "express": "^5.0.0"
      }
    },
    "node_modules/express": {
      "version": "5.1.0",
      "integrity": "sha512-example-integrity-value"
    }
  }
}
```

The example integrity value is illustrative, not a usable package checksum.

Lockfiles help ensure that different environments install consistent dependency versions.

They also provide scanners with a more accurate representation of the resolved dependency tree.

### 🖆 Why Lockfiles Matter

Without a lockfile, two installations may resolve different versions within the same declared version range.

This can cause:

* Inconsistent builds.
* Unexpected dependency changes.
* Difficult vulnerability investigations.
* Different behavior between development and production.
* Reduced reproducibility.

Commit the appropriate lockfile to version control and review changes carefully.

For npm projects, use:

```bash
npm ci
```

`npm ci` installs dependencies from the lockfile and fails when the manifest and lockfile are inconsistent.

It is particularly useful in automated build environments.

# 🗁 Understanding CVEs and Security Advisories

Dependency scanners commonly use vulnerability databases and security advisories to identify affected packages.

### 🖆 Common Vulnerability and Exposure (CVE)

A CVE is a standardized identifier assigned to a publicly known cybersecurity vulnerability.

Example identifier:

```text
CVE-2025-12345
```

A CVE record may include:

* Vulnerability description.
* Affected software.
* References and technical details.
* Severity information.
* Remediation references.
* Associated vulnerability classifications.

Not every dependency vulnerability has a CVE identifier. Some are published through ecosystem-specific advisories or other vulnerability databases.

### 🖆 Common Vulnerability Scoring System (CVSS)

CVSS provides a standardized method for describing the severity of vulnerabilities.

Scores range from 0.0 to 10.0.

| CVSS Score | Severity |
|---|---|
| 0.0 | None |
| 0.1–3.9 | Low |
| 4.0–6.9 | Medium |
| 7.0–8.9 | High |
| 9.0–10.0 | Critical |

CVSS is useful for prioritization, but it should not be treated as a complete measure of application risk.

A vulnerability with a high CVSS score may not be reachable in a particular application.

A vulnerability with a lower score may be especially important if it affects an exposed, business-critical component.

Consider:

* Whether the vulnerable functionality is used.
* Whether the affected component is reachable.
* Whether exploitation requires authentication.
* Whether the application exposes the affected functionality.
* Whether compensating controls exist.
* Whether an exploit is publicly available.
* Whether a patched version exists.

# 🗁 Reachability and Exploitability

Dependency scanners identify known vulnerable components, but the presence of a vulnerable package does not automatically prove that the application is exploitable.

Two important concepts help improve vulnerability prioritization.

### 🖆 Reachability Analysis

Reachability analysis determines whether application execution can reach the vulnerable code.

For example:

```text
Application
    │
    ▼
Third-party package
    │
    ├── Safe function
    │
    └── Vulnerable function
```

If the application never executes the vulnerable function, the immediate exploitability may be lower.

However, this does not eliminate the vulnerability. Application behavior can change, and other execution paths may exist.

### 🖆 Exploitability Analysis

Exploitability analysis evaluates whether an attacker can practically trigger the vulnerability.

Consider:

* Attacker-controlled input.
* Network exposure.
* Required privileges.
* Authentication requirements.
* Execution conditions.
* Available exploit techniques.
* Existing security controls.

A useful prioritization model considers both vulnerability severity and application context.

# 🗁 Common Dependency Vulnerabilities

Dependency vulnerabilities can introduce several security problems.

| Vulnerability Type | Potential Impact |
|---|---|
| Remote Code Execution | Attacker executes unauthorized code |
| SQL Injection | Unauthorized database queries |
| Cross-Site Scripting | Malicious scripts execute in browsers |
| Prototype Pollution | Unexpected JavaScript object behavior |
| Denial of Service | Application availability is disrupted |
| Path Traversal | Unauthorized file access |
| Authentication Bypass | Security checks are circumvented |
| Information Disclosure | Sensitive information is exposed |
| Cryptographic Weakness | Confidentiality or integrity is weakened |

A vulnerability's actual impact depends on its implementation and the application's use of the affected package.

# 🗁 Dependency Risks in the Node.js Ecosystem

The npm ecosystem offers a large package collection, but it also introduces software supply-chain risks.

### 🖆 Typosquatting

Attackers publish malicious packages with names similar to popular packages.

For example:

```text
express
expres
expresss
```

A developer may accidentally install an attacker-controlled package because of a spelling mistake.

Mitigation:

* Verify package names before installation.
* Prefer well-established packages.
* Review package ownership and publication history.
* Use approved dependency lists where appropriate.

### 🖆 Dependency Confusion

Dependency confusion occurs when a package manager resolves an unintended public package instead of an internal private package.

This can happen when internal and public package names overlap.

Mitigation:

* Use package scopes for private packages.
* Configure trusted package registries.
* Apply explicit registry mappings.
* Verify package provenance.
* Restrict publishing permissions.

### 🖆 Compromised Maintainers

An attacker may compromise a legitimate package maintainer's account and publish a malicious package version.

Mitigation:

* Monitor package releases.
* Review unexpected version changes.
* Use lockfiles.
* Verify package provenance where available.
* Monitor security advisories.
* Restrict automated dependency updates to reviewed changes.

### 🖆 Malicious Lifecycle Scripts

npm packages can define lifecycle scripts that execute during installation or other package operations.

Examples include:

```json
{
  "scripts": {
    "preinstall": "node scripts/preinstall.js",
    "install": "node scripts/install.js",
    "postinstall": "node scripts/postinstall.js"
  }
}
```

A malicious lifecycle script could attempt to:

* Read environment variables.
* Access local files.
* Exfiltrate credentials.
* Modify project files.
* Execute unauthorized commands.

Mitigation:

* Review unfamiliar package installation scripts.
* Use restricted build environments.
* Avoid exposing production secrets during dependency installation.
* Apply appropriate package installation controls.
* Review dependency changes before merging.

npm supports:

```bash
npm ci --ignore-scripts
```

This disables package lifecycle scripts during installation. Some packages require installation scripts to function correctly, so test compatibility before adopting this option.

### 🖆 Abandoned Packages

An abandoned package may no longer receive security updates.

Even if it has no known vulnerability today, future vulnerabilities may remain unpatched.

Mitigation:

* Review maintenance activity.
* Check release history.
* Evaluate alternatives.
* Consider maintaining a necessary internal fork.
* Monitor newly disclosed vulnerabilities.

### 🖆 Unpinned Dependencies

Broad dependency ranges can introduce unexpected package updates.

For example:

```json
{
  "dependencies": {
    "example-library": "*"
  }
}
```

This allows an excessively broad range of versions.

Mitigation:

* Use deliberate version ranges.
* Commit lockfiles.
* Review dependency updates.
* Use reproducible installation commands.

# 🗁 Scanning Dependencies with npm

npm includes built-in commands for dependency inspection and vulnerability auditing.

### 🖆 npm audit

Run:

```bash
npm audit
```

This checks the dependency tree against known vulnerability information available to npm.

It reports findings such as:

* Vulnerable package names.
* Affected versions.
* Severity levels.
* Dependency paths.
* Available remediation information.

### 🖆 npm audit --omit=dev

Run:

```bash
npm audit --omit=dev
```

This audits the installed dependency tree while omitting development dependencies from the audit calculation.

It is useful when evaluating production dependency exposure.

It does not replace a full development dependency audit.

### 🖆 npm audit --json

Run:

```bash
npm audit --json
```

This produces machine-readable JSON output.

It is useful for:

* CI/CD processing.
* Custom reporting.
* Security dashboards.
* Automated vulnerability analysis.

### 🖆 npm ls

Run:

```bash
npm ls
```

This displays the installed dependency tree.

To inspect a specific package:

```bash
npm ls lodash
```

This helps identify which dependency introduces a particular package.

### 🖆 npm outdated

Run:

```bash
npm outdated
```

This identifies dependencies with newer available versions.

An outdated package is not necessarily vulnerable, and an updated package is not necessarily secure.

Version updates should be evaluated alongside vulnerability information and compatibility requirements.

### 🖆 npm audit fix

Run:

```bash
npm audit fix
```

This attempts to resolve vulnerabilities through compatible dependency updates.

However, automated remediation must be reviewed.

It may change dependency versions and lockfile contents, and it may not resolve every finding.

Avoid automatically applying potentially breaking updates without evaluating their impact.

### 🖆 npm audit fix --force

Run:

```bash
npm audit fix --force
```

This can permit updates outside normal semver compatibility constraints, potentially introducing breaking changes.

Use it only when the resulting dependency changes have been carefully evaluated and tested.

# 🗁 Practical Dependency Scanning Workflow

A typical npm security workflow can be organized as follows:

```mermaid
flowchart TD
    A[Review package.json] --> B[Inspect package-lock.json]
    B --> C[Install with npm ci]
    C --> D[Run npm audit]
    D --> E{Vulnerabilities Found?}
    E -->|No| F[Record Scan Results]
    E -->|Yes| G[Identify Affected Packages]
    G --> H[Evaluate Severity and Reachability]
    H --> I[Select Remediation]
    I --> J[Update or Replace Dependency]
    J --> K[Run Tests and Security Checks]
    K --> L{Remediation Successful?}
    L -->|Yes| F
    L -->|No| I
```

Recommended commands:

```bash
# Install dependencies reproducibly
npm ci

# Inspect installed dependency tree
npm ls

# Check available dependency updates
npm outdated

# Scan all relevant dependencies
npm audit

# Evaluate production dependencies
npm audit --omit=dev

# Generate machine-readable audit results
npm audit --json
```

# 🗁 Automated Dependency Scanning Tools

Several tools can automate dependency analysis.

### 🖆 npm Audit

Built into npm and useful for identifying known vulnerabilities in npm dependency trees.

### 🖆 Dependabot

Dependabot can monitor repository dependencies and create pull requests for available security updates.

It can help automate:

* Vulnerability alerts.
* Dependency update proposals.
* Version maintenance.
* Security remediation workflows.

### 🖆 Renovate

Renovate automates dependency updates across supported package ecosystems.

It supports:

* Dependency update pull requests.
* Version grouping.
* Update schedules.
* Dependency policies.
* Automated lockfile maintenance.

### 🖆 Snyk

Snyk provides Software Composition Analysis and related security capabilities.

It can help identify vulnerabilities in dependencies and recommend remediation.

### 🖆 OSV-Scanner

OSV-Scanner uses the Open Source Vulnerabilities database to identify known vulnerabilities in software dependencies.

It supports several ecosystems and can analyze dependency information and lockfiles.

### 🖆 Trivy

Trivy is a security scanner that can analyze multiple software artifacts, including:

* Application dependencies.
* Container images.
* Operating system packages.
* Filesystem contents.
* Infrastructure configuration.

It is particularly useful when dependency scanning is part of a broader container and infrastructure security process.

### 🖆 GitHub Dependency Review

GitHub Dependency Review helps evaluate dependency changes introduced through pull requests.

It can identify vulnerable dependency updates before they are merged.

# 🗁 Dependency Scanning in CI/CD

Dependency scanning should be integrated into automated development workflows.

A CI/CD pipeline can perform dependency checks during:

* Pull request validation.
* Continuous integration.
* Release preparation.
* Container image creation.
* Production deployment.

The following example demonstrates npm dependency scanning in GitHub Actions.

```yaml
name: Dependency Security Scan

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

  schedule:
    - cron: "0 4 * * 1"

permissions:
  contents: read

jobs:
  dependency-scan:
    name: Dependency Audit
    runs-on: ubuntu-latest

    permissions:
      contents: read

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run dependency audit
        run: npm audit --audit-level=high

      - name: Run production dependency audit
        run: npm audit --omit=dev --audit-level=high
```

The action references above illustrate workflow structure. In production, pin third-party actions to reviewed full commit SHAs and update those references through a controlled process.

This workflow:

1. Runs on pushes to the main branch.
2. Runs when pull requests target the main branch.
3. Performs a scheduled weekly scan.
4. Checks out the repository.
5. Installs dependencies from the lockfile.
6. Runs dependency vulnerability checks.
7. Fails the relevant audit step when findings meet the configured severity threshold.

The severity threshold is a policy decision. Some projects may choose to block critical and high findings, while others may use different thresholds based on exposure and risk.

# 🗁 CI/CD Security Gate Strategies

A dependency scanning pipeline should have clearly defined policies.

| Finding | Suggested Handling |
|---|---|
| Critical vulnerability | Block release and investigate immediately |
| High vulnerability | Block or require security approval |
| Medium vulnerability | Create remediation task with priority |
| Low vulnerability | Track and remediate according to policy |
| No available patch | Document risk and apply mitigations |
| Confirmed false positive | Record evidence and review periodically |

Avoid using severity alone as the only release decision.

Consider exploitability, reachability, deployment exposure, and business impact.

# 🗁 Remediating Vulnerable Dependencies

Finding a vulnerability is only the first step. The next step is selecting an appropriate remediation.

### 🖆 Upgrade to a Patched Version

The preferred remediation is usually upgrading to a fixed version.

Example:

```bash
npm install example-library@latest
```

For production dependencies:

```bash
npm install example-library@latest --save
```

Review the resulting manifest and lockfile changes.

Do not assume the latest version is automatically the correct choice. Check compatibility and release notes.

### 🖆 Apply a Security Patch

If a package provides a specific security release, upgrade to that release.

For example:

```bash
npm install example-library@2.4.7
```

Use the actual patched version recommended by the package maintainer or security advisory.

### 🖆 Replace the Dependency

If a package is abandoned, compromised, or no longer suitable, replace it with a maintained alternative.

Before replacement, evaluate:

* Security maintenance.
* Functionality.
* Performance.
* Compatibility.
* License.
* Community adoption.
* Long-term support.

### 🖆 Remove Unused Dependencies

Unused dependencies unnecessarily increase the application's attack surface.

Identify unnecessary packages:

```bash
npm ls
```

Remove a package:

```bash
npm uninstall example-library
```

Then run tests and inspect the resulting lockfile.

### 🖆 Use npm Overrides Carefully

npm supports dependency overrides for controlling transitive dependency versions.

Example:

```json
{
  "overrides": {
    "vulnerable-package": "2.4.7"
  }
}
```

Overrides can be useful when a direct dependency has not yet adopted a patched transitive version.

However, forcing a different version can introduce incompatibilities.

Verify the resulting dependency tree and run relevant tests.

### 🖆 Apply Temporary Mitigations

Sometimes no patched version exists.

Possible temporary mitigations include:

* Disabling the affected functionality.
* Restricting access to vulnerable endpoints.
* Applying input validation.
* Limiting network exposure.
* Removing the affected feature.
* Isolating the affected component.

Document the remaining risk and establish a remediation deadline.

# 🗁 Evaluating Dependency Updates

Before merging dependency updates, review the changes carefully.

Important review questions include:

* Is the package name correct?
* Is the proposed version legitimate?
* Does the update resolve the reported vulnerability?
* Are there breaking changes?
* Has the package introduced new dependencies?
* Have lifecycle scripts changed?
* Is the maintainer or publisher trustworthy?
* Does the package support the application's runtime?
* Are there changes to licenses or provenance?
* Do automated tests pass?

A dependency update should be treated as a software change, not merely a routine version-number modification.

# 🗁 Software Bill of Materials (SBOM)

A Software Bill of Materials is a structured inventory of software components included in an application or software product.

It helps organizations understand the components used to build and distribute their software.

An SBOM can contain:

* Component names.
* Component versions.
* Package identifiers.
* Suppliers and publishers.
* Dependency relationships.
* License information.
* Package references.
* Integrity information.

### 🖆 Why SBOMs Matter

An SBOM helps answer questions such as:

* Which applications use a vulnerable library?
* Which package versions are deployed?
* Does a particular product contain an affected component?
* Which dependencies require an update?
* Which open-source licenses are included?

SBOMs are especially useful when organizations manage many applications or distributed software products.

### 🖆 Common SBOM Formats

**CycloneDX**

CycloneDX is a standard designed for describing software component inventories and supply-chain information.

It supports dependency relationships and vulnerability-related information.

**SPDX**

Software Package Data Exchange (SPDX) is an open standard for communicating software component and license information.

It is widely used for software supply-chain transparency and license compliance.

### 🖆 Generating an SBOM

An SBOM can be generated using suitable tooling.

For example, Syft can generate an SBOM for a project directory:

```bash
syft dir:. -o cyclonedx-json > sbom.json
```

To generate an SPDX JSON document:

```bash
syft dir:. -o spdx-json > sbom-spdx.json
```

The resulting document should be reviewed and stored according to the organization's artifact management and security policies.

An SBOM is an inventory, not a security certification. Its usefulness depends on accuracy, completeness, and whether it represents the actual deployed software.

# 🗁 Container and Operating System Dependency Scanning

Application dependency scanning is only one part of software composition security.

A deployed application may also depend on:

* Operating system packages.
* Container base images.
* System libraries.
* Runtime environments.
* Native binaries.
* Additional services and agents.

For example:

```dockerfile
FROM node:22-bookworm-slim

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY dist ./dist

CMD ["node", "dist/server.js"]
```

Even if the npm dependency tree is secure, the container base image may contain vulnerable operating system packages.

A broader scanning strategy should evaluate:

1. Application dependencies.
2. Container base images.
3. Operating system packages.
4. Build tools.
5. Runtime components.
6. Deployed artifacts.

Example Trivy commands:

```bash
# Scan project filesystem
trivy fs .

# Scan a container image
trivy image my-api:latest

# Generate an SBOM
trivy fs --format cyclonedx --output sbom.json .
```

Filesystem and image scans may overlap in their findings, but they examine different software artifacts and should be configured accordingly.

# 🗁 Dependency Scanning and License Compliance

Open-source dependencies are distributed under different licenses.

Some licenses impose conditions on redistribution, modification, or distribution of derivative works.

SCA tools may identify licenses such as:

* MIT.
* Apache-2.0.
* BSD-3-Clause.
* GPL-3.0.
* LGPL-3.0.
* MPL-2.0.

Organizations should define license policies based on their legal and distribution requirements.

A dependency may have no known security vulnerability but still violate an organization's license policy.

License compliance and vulnerability management are related SCA activities, but they address different risks.

# 🗁 False Positives and False Negatives

Dependency scanning is useful, but automated detection is not perfect.

### 🖆 False Positives

A false positive occurs when a scanner reports a vulnerability that does not actually affect the evaluated component or application context.

Possible causes include:

* Incorrect package identification.
* Version-matching errors.
* Unused vulnerable functionality.
* Platform-specific conditions.
* Incorrect advisory metadata.
* Vulnerability conditions that are not applicable.

Investigate findings before suppressing them.

Record the technical evidence and rationale.

### 🖆 False Negatives

A false negative occurs when a scanner fails to identify an actual vulnerability.

Possible causes include:

* Incomplete dependency information.
* Unknown vulnerabilities.
* Newly disclosed security issues.
* Unrecognized package formats.
* Incorrect version metadata.
* Vulnerabilities outside the scanner's database.
* Hidden or dynamically downloaded dependencies.

A clean scan does not prove that an application is secure.

Use dependency scanning alongside code review, static analysis, dynamic testing, and secure development practices.

# 🗁 Managing Security Exceptions

Some vulnerabilities cannot be immediately remediated.

For example:

* No patched version is available.
* An upgrade introduces breaking changes.
* A required package is no longer maintained.
* The vulnerability is not currently reachable.
* A temporary mitigation reduces the risk.

A documented exception should include:

| Field | Description |
|---|---|
| Package | Affected dependency name |
| Version | Installed package version |
| Advisory | CVE or security advisory identifier |
| Severity | Reported vulnerability severity |
| Assessment | Technical impact analysis |
| Mitigation | Temporary security controls |
| Owner | Responsible engineering or security team |
| Expiration | Date when the exception must be reviewed |
| Remediation Plan | Planned permanent resolution |

Exceptions should have an owner and expiration date.

Do not permanently suppress findings simply to keep CI/CD pipelines green.

# 🗁 Secure Dependency Management Workflow

A mature dependency management process should cover the complete software lifecycle.

```mermaid
flowchart TD
    A[Select Dependency] --> B[Verify Package and Maintainer]
    B --> C[Review License and Provenance]
    C --> D[Install Dependency]
    D --> E[Commit Manifest and Lockfile]
    E --> F[Run Automated Dependency Scan]
    F --> G[Review Security Findings]
    G --> H[Upgrade or Mitigate]
    H --> I[Run Tests and Security Checks]
    I --> J[Build and Generate SBOM]
    J --> K[Scan Release Artifacts]
    K --> L[Deploy]
    L --> M[Continuous Vulnerability Monitoring]
    M --> F
```

This process makes dependency security an ongoing responsibility rather than a one-time installation task.

# 🗁 Recommended npm Security Scripts

A project can define consistent security commands in `package.json`.

```json
{
  "scripts": {
    "security:audit": "npm audit",
    "security:audit:prod": "npm audit --omit=dev",
    "security:audit:high": "npm audit --audit-level=high",
    "security:tree": "npm ls",
    "security:outdated": "npm outdated"
  }
}
```

Run them using:

```bash
npm run security:audit
npm run security:audit:prod
npm run security:audit:high
npm run security:tree
npm run security:outdated
```

These scripts provide a consistent interface for developers and CI/CD pipelines.

# 🗁 Best Practices

Follow these practices to reduce dependency-related security risks:

* Maintain an accurate dependency inventory.
* Commit and review package lockfiles.
* Use reproducible installation commands such as `npm ci`.
* Scan direct and transitive dependencies.
* Scan production and development dependencies.
* Monitor security advisories continuously.
* Prioritize vulnerabilities using severity and application context.
* Upgrade vulnerable dependencies promptly.
* Remove unnecessary packages.
* Verify package names and maintainers.
* Review dependency lifecycle scripts.
* Restrict build environments and protect CI/CD secrets.
* Use trusted package registries.
* Review automated dependency update pull requests.
* Pin third-party CI/CD actions to reviewed commit SHAs.
* Generate SBOMs for important release artifacts.
* Scan container images and operating system packages.
* Establish vulnerability remediation deadlines.
* Document exceptions with owners and expiration dates.
* Retest applications after dependency updates.
* Keep dependency scanning separate from assumptions about overall application security.

# 🗁 Dependency Scanning Checklist

Use this checklist when reviewing dependency security.

* [ ] All direct dependencies are identified.
* [ ] Transitive dependencies are included in scanning.
* [ ] Production dependencies are evaluated.
* [ ] Development dependencies are evaluated.
* [ ] Package manifests and lockfiles are committed.
* [ ] Lockfile changes are reviewed.
* [ ] Dependency installation is reproducible.
* [ ] Known vulnerabilities are identified.
* [ ] Severity and exploitability are evaluated.
* [ ] Vulnerable packages are upgraded or mitigated.
* [ ] Unused and abandoned packages are reviewed.
* [ ] Package provenance and maintainers are evaluated.
* [ ] Lifecycle scripts are reviewed where appropriate.
* [ ] Automated scanning is integrated into CI/CD.
* [ ] Container and operating system packages are scanned.
* [ ] SBOM generation is considered for release artifacts.
* [ ] License compliance is evaluated.
* [ ] Security exceptions are documented.
* [ ] Tests pass after dependency remediation.
* [ ] Continuous vulnerability monitoring is enabled.

# 🗁 Summary

Dependency scanning is a fundamental software supply-chain security practice.

It identifies known vulnerabilities and other risks in third-party components used by an application.

Important concepts include:

* **Direct dependencies:** Packages explicitly declared by the application.
* **Transitive dependencies:** Packages introduced by other dependencies.
* **Lockfiles:** Files that record resolved dependency versions and integrity information.
* **CVE:** A standardized identifier for publicly known vulnerabilities.
* **CVSS:** A framework for describing vulnerability severity.
* **SCA:** A broader practice for analyzing third-party software components.
* **SBOM:** A structured inventory of software components.
* **CI/CD integration:** Automated dependency checks throughout the development lifecycle.

For Node.js applications, npm audit, lockfile management, automated dependency updates, and CI/CD security gates provide a practical foundation.

However, dependency scanning alone cannot guarantee software security. It should be combined with secure coding, code review, static analysis, dynamic testing, container scanning, and continuous security monitoring.

The objective is not simply to eliminate scanner findings. It is to understand the software components an application depends on, evaluate their risks, and maintain a controlled and verifiable dependency supply chain.
