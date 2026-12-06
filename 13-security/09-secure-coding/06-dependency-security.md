# Dependency Security

Dependency security is the practice of identifying, evaluating, protecting, and maintaining third-party libraries, frameworks, packages, and external components used by an application.

Modern software applications rarely operate entirely on custom-written code. They depend on external packages for functionality such as authentication, database access, HTTP communication, encryption, logging, validation, and user interfaces.

These dependencies accelerate development, but they also introduce security risks.

A vulnerability in a single dependency can compromise an entire application, even when the application's own source code is secure.

# 🗁 What Are Software Dependencies?

A software dependency is an external package or component required by an application to perform specific functionality.

For example, a Node.js application might use:

```json
{
  "dependencies": {
    "express": "^5.1.0",
    "jsonwebtoken": "^9.0.2",
    "zod": "^4.0.0"
  }
}
```

Each package may depend on additional packages, creating a dependency tree.

```mermaid
flowchart TD
    A["Node.js Application"] --> B["Express"]
    A --> C["JSON Web Token Library"]
    A --> D["Zod"]
    B --> E["Dependency A"]
    B --> F["Dependency B"]
    E --> G["Transitive Dependency"]
    F --> H["Transitive Dependency"]
```

Dependencies are commonly classified into two categories:

| Type | Description | Example |
|---|---|---|
| Direct dependency | Explicitly installed by the application | Express |
| Transitive dependency | Installed because another dependency requires it | A package used internally by Express |

Both direct and transitive dependencies must be included in security assessments.

# 🗁 Why Dependency Security Matters

Third-party packages can introduce vulnerabilities into otherwise secure applications.

Common risks include:

* Known vulnerabilities in outdated packages.
* Malicious packages published to public registries.
* Compromised package maintainer accounts.
* Dependency confusion attacks.
* Typosquatting packages.
* Malicious installation scripts.
* Abandoned or unmaintained libraries.
* Insecure transitive dependencies.
* Compromised package distribution infrastructure.
* Vulnerable development and build tools.

# 🗁 Common Dependency Vulnerabilities

A dependency vulnerability is a security weakness in a third-party component that may be exploited under certain conditions.

Examples include:

| Vulnerability | Description |
|---|---|
| Remote Code Execution | Attacker executes code through a vulnerable component |
| Prototype Pollution | Unexpected modification of JavaScript object prototypes |
| Path Traversal | Unauthorized access to files outside an intended directory |
| ReDoS | Denial of service through computationally expensive regular expressions |
| SQL Injection | Unsafe query construction in a dependency |
| Cross-Site Scripting | Unsafe handling of browser-rendered content |
| Authentication Bypass | Weakness in authentication-related functionality |
| Insecure Deserialization | Unsafe processing of serialized data |

A vulnerability's practical impact depends on how the affected component is used, its configuration, and the application's exposure.

# 🗁 Dependency Management in Node.js

Node.js projects commonly manage dependencies through npm, Yarn, or pnpm.

Example installation:

```bash
npm install express
```

Development dependency:

```bash
npm install --save-dev typescript
```

Inspect installed packages:

```bash
npm ls
```

Inspect outdated dependencies:

```bash
npm outdated
```

Check for known vulnerabilities:

```bash
npm audit
```

Review dependency information:

```bash
npm explain express
```

These commands help developers understand which packages are installed and why they are present.

# 🗁 Dependency Lockfiles

A lockfile records the resolved dependency versions used by a project.

Common lockfiles include:

| Package manager | Lockfile |
|---|---|
| npm | `package-lock.json` |
| Yarn | `yarn.lock` |
| pnpm | `pnpm-lock.yaml` |

Example:

```json
{
  "name": "secure-api",
  "version": "1.0.0",
  "lockfileVersion": 3,
  "packages": {
    "node_modules/express": {
      "version": "5.1.0",
      "resolved": "https://registry.npmjs.org/express/-/express-5.1.0.tgz",
      "integrity": "sha512-example"
    }
  }
}
```

The integrity value above is illustrative, not a usable package integrity hash.

Lockfiles provide several security and reliability benefits:

* Reproducible dependency installation.
* More predictable application builds.
* Visibility into resolved dependency versions.
* Integrity verification for supported package sources.
* Better detection of unexpected dependency changes.

Commit the appropriate lockfile to version control.

For CI and production builds, use the package manager's lockfile-enforcing installation command.

npm:

```bash
npm ci
```

Yarn:

```bash
yarn install --immutable
```

pnpm:

```bash
pnpm install --frozen-lockfile
```

Use the command appropriate to the package manager and version configured by the project.

# 🗁 Semantic Versioning and Dependency Updates

Semantic Versioning commonly follows this format:

```text
MAJOR.MINOR.PATCH
```

For example:

```text
5.2.3
```

| Component | Meaning |
|---|---|
| MAJOR | Incompatible API changes |
| MINOR | Backward-compatible functionality |
| PATCH | Backward-compatible bug fixes |

Package version ranges influence which versions a package manager may resolve.

Examples:

```json
{
  "dependencies": {
    "package-a": "5.2.3",
    "package-b": "^5.2.3",
    "package-c": "~5.2.3"
  }
}
```

* Exact version: `5.2.3`
* Caret range: `^5.2.3`
* Tilde range: `~5.2.3`

Version ranges do not guarantee security. A newer compatible release may still contain vulnerabilities, and a major release may contain important security fixes.

Review dependency updates instead of blindly assuming that every update is safe.

# 🗁 Vulnerability Scanning

Dependency vulnerability scanning identifies packages associated with known security advisories.

A scanner typically compares dependency information against vulnerability databases and security advisories.

Useful tools include:

| Tool | Purpose |
|---|---|
| npm audit | Checks npm dependency vulnerabilities |
| Snyk | Dependency and application security analysis |
| OSV-Scanner | Scans dependencies against the OSV database |
| Dependabot | Identifies vulnerable and outdated dependencies and proposes updates |
| Renovate | Automates dependency update management |
| Trivy | Scans dependencies, container images, and other artifacts |
| OWASP Dependency-Check | Identifies dependencies associated with known vulnerabilities |

Example:

```bash
npm audit
```

To inspect machine-readable results:

```bash
npm audit --json
```

A vulnerability scanner does not prove that an application is secure. Findings require review, prioritization, and remediation.

# 🗁 Understanding Vulnerability Severity

Security findings should be prioritized according to severity and practical risk.

Common severity categories include:

| Severity | General meaning |
|---|---|
| Critical | Extremely serious vulnerability with potentially severe impact |
| High | Significant security risk |
| Medium | Moderate security risk |
| Low | Limited security impact |

The Common Vulnerability Scoring System (CVSS) provides a standardized method for assessing vulnerability severity.

However, a CVSS score alone does not determine the application's actual risk.

Consider:

* Whether the vulnerable component is reachable.
* Whether the affected functionality is enabled.
* Whether authentication is required.
* Whether exploitation is practical.
* Whether sensitive data or critical systems are affected.
* Whether a public exploit exists.
* Whether compensating controls are present.

# 🗁 Software Composition Analysis

Software Composition Analysis (SCA) identifies and evaluates third-party components used by an application.

SCA tools can provide:

* Dependency inventories.
* Known vulnerability detection.
* License identification.
* Transitive dependency analysis.
* Version and update information.
* Component risk reporting.
* Software Bill of Materials generation.

Example dependency inventory:

```text
Application
├── express
│   ├── accepts
│   ├── body-parser
│   └── other dependencies
├── jsonwebtoken
│   └── transitive dependencies
└── zod
```

An SCA process helps development teams understand their software supply chain.

# 🗁 Software Bill of Materials

A Software Bill of Materials (SBOM) is a structured inventory of software components included in an application or software artifact.

It can describe:

* Component names.
* Package versions.
* Suppliers and publishers.
* Package identifiers.
* Dependency relationships.
* License information.
* Integrity hashes.

Two commonly used SBOM formats are:

* SPDX.
* CycloneDX.

Example simplified SBOM:

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.6",
  "components": [
    {
      "type": "library",
      "name": "express",
      "version": "5.1.0",
      "purl": "pkg:npm/express@5.1.0"
    },
    {
      "type": "library",
      "name": "zod",
      "version": "4.0.0",
      "purl": "pkg:npm/zod@4.0.0"
    }
  ]
}
```

This is a simplified illustrative example rather than a complete production SBOM.

SBOMs help organizations determine whether their software contains components affected by newly disclosed vulnerabilities.

# 🗁 Supply Chain Attacks

A software supply chain attack targets the process through which software is developed, distributed, or delivered.

Attackers may compromise:

* Package registries.
* Package maintainer accounts.
* Build systems.
* Source repositories.
* Dependency publishing workflows.
* CI/CD pipelines.
* Software update mechanisms.

Common attack techniques include:

**Typosquatting**

Publishing a malicious package with a name similar to a popular package.

Example:

```text
express
expres
expresss
```

**Dependency confusion**

Exploiting package resolution behavior to cause an internal application to download an unintended public package instead of its private dependency.

**Malicious package updates**

Publishing a compromised version of a previously legitimate package.

**Compromised maintainer accounts**

Using stolen maintainer credentials to publish malicious releases.

**Build pipeline compromise**

Manipulating build infrastructure to inject malicious code into generated artifacts.

# 🗁 Secure Package Installation

Package installation should be performed through trusted package managers and approved package sources.

Recommended practices:

* Verify package names before installation.
* Prefer established and actively maintained packages.
* Review package ownership and repository history.
* Inspect installation scripts.
* Use lockfiles.
* Verify package integrity where supported.
* Restrict registry access where appropriate.
* Avoid installing unnecessary packages.
* Monitor package security advisories.
* Review unexpected dependency changes.

npm provides an option to skip package lifecycle scripts during installation:

```bash
npm ci --ignore-scripts
```

This can reduce exposure to malicious installation scripts, but it may break dependencies that legitimately require setup scripts. Evaluate it as part of the build process rather than applying it without testing.

# 🗁 Dependency Update Strategy

Keeping dependencies updated reduces exposure to known vulnerabilities and unsupported software.

A practical update workflow:

```mermaid
flowchart TD
    A["Inventory Dependencies"] --> B["Scan for Vulnerabilities"]
    B --> C{"Security Finding?"}
    C -->|"No"| D["Continue Monitoring"]
    C -->|"Yes"| E["Assess Impact and Exploitability"]
    E --> F["Identify Fixed Version"]
    F --> G["Update Dependency"]
    G --> H["Run Automated Tests"]
    H --> I{"Tests Pass?"}
    I -->|"No"| J["Investigate Compatibility"]
    J --> G
    I -->|"Yes"| K["Review and Merge Update"]
    K --> L["Deploy and Monitor"]
```

Update priorities should consider severity, exposure, available fixes, and application-specific risk.

# 🗁 Automated Dependency Updates

Automation reduces the effort required to monitor and update dependencies.

Dependabot can identify outdated or vulnerable dependencies and create pull requests.

Example GitHub Dependabot configuration:

```yaml
version: 2

updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
```

This configuration checks npm dependencies weekly and limits the number of open update pull requests.

Automated updates should still pass:

* Code review.
* Automated testing.
* Security checks.
* Compatibility verification.
* Deployment validation.

Do not automatically merge every dependency update without considering the application's risk and testing requirements.

# 🗁 Dependency Pinning and Integrity

Dependency pinning controls which package versions are accepted by a project.

Lockfiles provide resolved-version control, while package integrity checks help detect unexpected package content.

For higher-assurance environments, consider:

* Trusted package registries.
* Registry allowlists.
* Package integrity verification.
* Signed package provenance where available.
* Restricted publishing permissions.
* Controlled dependency update workflows.
* Reproducible build environments.

Do not assume that a pinned package is automatically secure. A pinned version can still contain a known vulnerability or become compromised through its distribution channel.

# 🗁 Handling Vulnerable Dependencies

When a vulnerable dependency is discovered, follow a controlled remediation process.

1. Identify the affected package and version.
2. Determine whether it is a direct or transitive dependency.
3. Review the security advisory.
4. Assess whether the vulnerable functionality is reachable.
5. Identify a patched or unaffected version.
6. Update the dependency or apply an appropriate mitigation.
7. Run tests and security scans.
8. Review the resulting lockfile changes.
9. Deploy the update.
10. Verify the vulnerability is no longer present.

If no fixed version is available, consider replacing the package, disabling the affected functionality, or implementing a documented mitigation.

Do not treat deleting a scanner finding or suppressing an alert as remediation.

# 🗁 Dependency Security in CI/CD

Dependency security should be integrated into continuous integration and deployment pipelines.

Example GitHub Actions workflow:

```yaml
name: Dependency Security

on:
  push:
    branches:
      - main
  pull_request:
  schedule:
    - cron: "0 3 * * 1"

permissions:
  contents: read

jobs:
  dependency-audit:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Audit dependencies
        run: npm audit --audit-level=high
```

The example uses major action references for illustration. Production workflows should use appropriately verified action versions, preferably pinned to reviewed commit SHAs.

The audit threshold determines which findings cause the job to fail. Security teams should define the threshold and exception process according to organizational risk.

# 🗁 Dependency Security Policies

Organizations should define policies governing which third-party components may be used.

A dependency security policy can include:

* Approved package registries.
* Minimum maintenance requirements.
* Supported version requirements.
* Vulnerability remediation timelines.
* License compliance requirements.
* Package ownership verification.
* Required automated scanning.
* Dependency review procedures.
* Exception approval requirements.
* SBOM generation requirements.

These policies help maintain consistent security standards across development teams.

# 🗁 Dependency Security Best Practices

1. Maintain an inventory of direct and transitive dependencies.
2. Use a trusted package manager and registry.
3. Commit dependency lockfiles.
4. Install dependencies using reproducible commands in CI/CD.
5. Scan dependencies regularly for known vulnerabilities.
6. Keep supported dependencies updated.
7. Review package ownership, maintenance, and reputation.
8. Minimize unnecessary third-party packages.
9. Inspect installation scripts and package lifecycle behavior.
10. Generate SBOMs where appropriate.
11. Monitor security advisories.
12. Automate dependency update pull requests.
13. Review dependency changes before merging.
14. Verify package integrity and provenance where available.
15. Protect package publishing credentials.
16. Restrict CI/CD permissions.
17. Establish a vulnerability remediation process.
18. Track and document accepted security exceptions.

# 🗁 Key Takeaways

* Third-party dependencies are part of the application's attack surface.
* Both direct and transitive dependencies require security assessment.
* Lockfiles improve reproducibility but do not guarantee security.
* Software Composition Analysis helps identify vulnerable components.
* SBOMs provide visibility into software composition.
* Supply chain attacks can compromise trusted packages and build processes.
* Dependency updates should be reviewed, tested, and monitored.
* Automated scanning should be integrated into CI/CD pipelines.

Dependency security is an ongoing responsibility throughout the software development lifecycle. A secure application requires visibility into its dependencies, controlled update processes, and continuous monitoring of the software supply chain.
