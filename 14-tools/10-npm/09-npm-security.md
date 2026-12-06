# NPM Security

NPM security focuses on protecting Node.js projects from malicious packages, vulnerable dependencies, compromised credentials, supply-chain attacks, and unsafe installation scripts.

Modern JavaScript applications depend heavily on third-party packages. A single vulnerable or compromised dependency can introduce security weaknesses throughout an application.

This guide covers dependency auditing, vulnerability management, package integrity, authentication, supply-chain security, and secure dependency management practices.

# 🗁 Understanding NPM Security

NPM security involves protecting several parts of the package ecosystem.

| Security area | Description |
|---|---|
| Dependency security | Identify and fix vulnerable packages |
| Package integrity | Verify downloaded package contents |
| Supply-chain security | Reduce risks from compromised dependencies |
| Authentication | Protect npm accounts and publishing permissions |
| Access control | Restrict package and registry access |
| Lifecycle scripts | Control automatic code execution during installation |
| Secret management | Prevent credentials from entering packages or repositories |
| Configuration security | Maintain safe npm and project settings |

# 🗁 Understanding Dependency Vulnerabilities

A dependency vulnerability is a security weakness in a package or one of its dependencies.

Common vulnerability categories include:

* Remote Code Execution (RCE).
* Cross-Site Scripting (XSS).
* SQL Injection.
* Prototype Pollution.
* Denial of Service (DoS).
* Path Traversal.
* Regular Expression Denial of Service (ReDoS).
* Authentication and authorization weaknesses.

Example dependency tree:

```text
my-app
├── express
│   ├── body-parser
│   └── cookie
├── axios
│   └── follow-redirects
└── lodash
```

Even if the application directly uses only `express`, `axios`, and `lodash`, vulnerabilities in their transitive dependencies may affect the application.

# 🗁 Direct and Transitive Dependency Risks

**Direct dependencies**

Packages explicitly declared in your project's `package.json`.

```json
{
  "dependencies": {
    "express": "^5.0.0",
    "axios": "^1.0.0"
  }
}
```

**Transitive dependencies**

Packages installed because another dependency requires them.

For example:

```text
my-app
└── express
    └── some-dependency
        └── vulnerable-package
```

The application may be affected even though it never imports the vulnerable package directly.

Inspect the dependency tree:

```bash
npm ls
```

Inspect a specific dependency:

```bash
npm ls lodash
```

Find why a package is installed:

```bash
npm explain lodash
```

# 🗁 NPM Audit

`npm audit` checks the project's dependency tree against vulnerability information available to the configured npm registry.

Run an audit:

```bash
npm audit
```

The report may include:

* Vulnerable package names.
* Installed versions.
* Severity levels.
* Vulnerability descriptions.
* Affected dependency paths.
* Available fixes.
* Advisory references.

# 🗁 Understanding Vulnerability Severity

Npm reports vulnerability severity using four primary levels.

| Severity | Meaning |
|---|---|
| Low | Limited impact or exploitation conditions |
| Moderate | Meaningful security risk |
| High | Serious security weakness |
| Critical | Extremely serious vulnerability |

Severity is useful for prioritization, but it should not be the only factor in determining remediation urgency.

Consider:

* Whether the vulnerable code is reachable.
* Whether the affected feature is enabled.
* Whether an attacker can influence the relevant input.
* Whether the application is exposed to the internet.
* Whether a workaround exists.
* Whether a patch is available.

# 🗁 Running Security Audits

**Full dependency audit**

```bash
npm audit
```

Checks the dependency tree and reports known vulnerabilities.

**JSON output**

```bash
npm audit --json
```

Useful for automated processing and CI pipelines.

**Audit production dependencies**

```bash
npm audit --omit=dev
```

This focuses on the installed dependency tree without development dependencies.

**Set a severity threshold**

```bash
npm audit --audit-level=high
```

The command fails when vulnerabilities at or above the specified severity are found.

Available severity thresholds include:

```text
low
moderate
high
critical
```

**Audit fixable vulnerabilities**

```bash
npm audit fix
```

Npm attempts to update dependencies within compatible version constraints to resolve vulnerabilities.

Always review the resulting dependency changes and run tests afterward.

# 🗁 Understanding npm audit fix

`npm audit fix` attempts to resolve vulnerabilities without introducing changes outside the permitted dependency ranges when possible.

Example:

```bash
npm audit
npm audit fix
npm test
```

Important considerations:

* Some vulnerabilities require a major-version upgrade.
* Some issues have no available fix.
* A dependency may be abandoned.
* Updating a package can introduce regressions.
* The audit report may identify vulnerabilities that require manual investigation.

Review the changes:

```bash
git diff package.json package-lock.json
```

# 🗁 Force Fixing Vulnerabilities

Npm supports:

```bash
npm audit fix --force
```

This may install versions outside the declared dependency ranges, including versions with breaking changes.

Use it only after reviewing the proposed changes.

A safer workflow is:

```bash
npm audit
npm outdated
npm audit fix
npm test
npm run build
```

If a major upgrade is required, update the affected dependency deliberately and verify application compatibility.

# 🗁 Understanding package-lock.json Security

The `package-lock.json` file records the resolved dependency tree.

It helps ensure that developers and CI environments install consistent dependency versions.

Example:

```json
{
  "name": "my-app",
  "lockfileVersion": 3,
  "packages": {
    "": {
      "dependencies": {
        "lodash": "^4.17.21"
      }
    },
    "node_modules/lodash": {
      "version": "4.17.21",
      "resolved": "https://registry.npmjs.org/lodash/-/lodash-4.17.21.tgz",
      "integrity": "sha512-example-integrity-value"
    }
  }
}
```

The `integrity` field records a cryptographic integrity value for the downloaded package content.

Npm uses integrity information to detect content that does not match the expected package archive.

Best practices:

* Commit `package-lock.json`.
* Do not manually edit lockfile integrity values.
* Review lockfile changes during dependency updates.
* Use `npm ci` in CI environments.
* Avoid deleting the lockfile merely to resolve dependency conflicts.

# 🗁 Reproducible Dependency Installation

`npm ci` performs a clean installation based on the existing lockfile.

```bash
npm ci
```

Characteristics:

* Removes the existing `node_modules` directory.
* Installs the dependency tree from the lockfile.
* Does not rewrite the lockfile.
* Fails when the lockfile and `package.json` are inconsistent.

This is particularly useful for CI/CD pipelines.

Example workflow:

```bash
npm ci
npm audit
npm test
npm run build
```

Reproducible installation reduces unexpected dependency changes between environments.

# 🗁 Understanding Supply-Chain Attacks

A software supply-chain attack targets the tools, dependencies, or distribution mechanisms used to build and deliver software.

Npm projects can be affected by:

* Malicious packages.
* Compromised maintainer accounts.
* Typosquatting.
* Dependency confusion.
* Compromised package versions.
* Malicious installation scripts.
* Stolen publishing credentials.
* Compromised CI/CD workflows.

Example:

```text
Developer installs a package
          |
          v
Package contains malicious code
          |
          v
Installation or application execution
          |
          v
Sensitive information is exposed
```

Supply-chain security requires examining not only your own code but also the packages and automation involved in delivering it.

# 🗁 Typosquatting Attacks

Typosquatting occurs when attackers publish packages with names resembling popular packages.

For example:

```text
express
expres
exprees
expresss
```

A developer may accidentally install a malicious package because of a typing mistake.

Reduce the risk by:

* Checking package names carefully.
* Verifying the publisher.
* Reviewing package descriptions and repositories.
* Inspecting download and maintenance history.
* Using lockfiles.
* Avoiding unfamiliar packages with suspicious names.

Always verify a package before installing it.

# 🗁 Dependency Confusion

Dependency confusion occurs when a package manager or build process resolves an unintended package instead of the expected internal package.

Example:

An organization uses an internal package:

```text
@company/internal-utils
```

An insecure registry configuration or dependency resolution setup may allow an unintended public package to be selected.

Protection strategies:

* Use scoped internal package names.
* Configure registry mappings correctly.
* Control access to private registries.
* Validate dependency sources.
* Use lockfiles.
* Review unexpected registry or package URL changes.

# 🗁 Reviewing Packages Before Installation

Before installing an unfamiliar package, inspect its metadata.

**View package information**

```bash
npm view package-name
```

**Inspect the repository**

```bash
npm view package-name repository
```

**Inspect the publisher**

```bash
npm view package-name maintainers
```

**Inspect dependencies**

```bash
npm view package-name dependencies
```

**Inspect lifecycle scripts**

```bash
npm view package-name scripts
```

**Inspect available versions**

```bash
npm view package-name versions
```

For additional confidence, inspect the source repository and package archive.

A package with a large number of downloads is not automatically safe.

# 🗁 NPM Lifecycle Script Security

Npm packages can define scripts that execute during installation.

Example:

```json
{
  "scripts": {
    "preinstall": "node scripts/check.js",
    "install": "node scripts/install.js",
    "postinstall": "node scripts/setup.js"
  }
}
```

Depending on the installation context, these scripts may execute automatically.

Potential risks include:

* Unauthorized file access.
* Credential theft.
* Unexpected network communication.
* Malicious executable installation.
* Modification of project files.
* Execution of additional payloads.

Treat dependency installation as a code-execution boundary.

# 🗁 Ignoring Installation Scripts

You can suppress lifecycle scripts during installation:

```bash
npm install --ignore-scripts
```

For a clean installation:

```bash
npm ci --ignore-scripts
```

Important behavior:

* Installation lifecycle scripts are suppressed.
* Automatically associated pre and post hooks are suppressed.
* Explicitly requested npm scripts still execute, but their automatic pre and post hooks are not run.
* Packages that require native compilation or generated installation artifacts may not work correctly.

Use this option when it is compatible with the packages in your project.

# 🗁 Inspecting Installation Scripts

Review dependency metadata:

```bash
npm view package-name scripts
```

Inspect the installed package's manifest:

```bash
cat node_modules/package-name/package.json
```

Find lifecycle scripts in the dependency tree:

```bash
find node_modules -name package.json
```

For a large project, use an automated dependency inspection tool rather than manually reviewing every package.

# 🗁 NPM Authentication Security

Npm authentication protects package ownership, publishing privileges, and private package access.

Potential risks include:

* Stolen access tokens.
* Compromised npm accounts.
* Shared credentials.
* Exposed CI secrets.
* Unauthorized package publication.

Security practices:

* Enable two-factor authentication.
* Use strong, unique account credentials.
* Use narrowly scoped access tokens.
* Rotate credentials when exposure is suspected.
* Remove unused credentials.
* Never commit `.npmrc` authentication tokens.
* Protect publishing permissions.

# 🗁 Understanding .npmrc Security

The `.npmrc` file contains npm configuration.

Example:

```ini
registry=https://registry.npmjs.org/
save-exact=false
audit=true
```

A project-level `.npmrc` may contain registry configuration and other settings.

Avoid storing plaintext credentials in a committed file.

Unsafe example:

```ini
//registry.npmjs.org/:_authToken=YOUR_SECRET_TOKEN
```

Instead, use environment-variable substitution:

```ini
//registry.npmjs.org/:_authToken=${NPM_TOKEN}
```

Then provide `NPM_TOKEN` through a secure environment or CI secret manager.

Do not commit the actual token.

# 🗁 Protecting NPM Tokens

Npm supports access tokens with different permission levels.

Use the minimum privileges required for each workflow.

Examples of token use include:

* Read-only installation.
* Package publishing.
* Automation-specific authentication.

Token handling practices:

1. Never hardcode tokens in source files.
2. Store tokens in a secure secret manager.
3. Restrict token permissions.
4. Avoid sharing tokens between developers.
5. Rotate tokens periodically or when exposure is suspected.
6. Revoke unused or compromised tokens.
7. Use trusted publishing when supported.

# 🗁 Two-Factor Authentication

Two-factor authentication (2FA) adds another verification factor to account-sensitive operations.

It helps protect against unauthorized access even when a password has been compromised.

Npm supports account and publishing security controls.

Review account security:

<https://www.npmjs.com/settings>

For package publishers, configure the strongest authentication and publishing protections supported by the account and workflow.

# 🗁 Secure Package Publishing

Publishing security protects the integrity of packages distributed to consumers.

Before publishing:

```bash
npm test
npm run build
npm audit
npm pack --dry-run
```

Review:

* Package contents.
* Dependencies.
* Version number.
* Entry points.
* License.
* Documentation.
* Build output.
* Publishing permissions.

Publish only after the package has passed the project's release checks.

# 🗁 Trusted Publishing

Trusted publishing allows supported CI/CD systems to authenticate with npm using OpenID Connect (OIDC), instead of relying on a long-lived publishing token.

The general flow:

```mermaid id="q7vh4s"
flowchart TD
    A["CI workflow starts"] --> B["Workflow requests OIDC identity"]
    B --> C["npm verifies trusted publisher"]
    C --> D["Publishing authorization"]
    D --> E["Package published"]
```

Benefits:

* Reduces long-lived token management.
* Limits credential exposure.
* Establishes a relationship between the publishing workflow and package.
* Improves publishing security.

Trusted publishing requires a supported CI provider and matching configuration in the npm package settings.

# 🗁 Package Provenance

Provenance provides verifiable information about a package's origin and build process.

It helps consumers inspect whether a published artifact is associated with an expected source repository and workflow.

Example:

```bash
npm publish --provenance
```

Provenance is most useful when combined with:

* Trusted publishing.
* Protected source repositories.
* Reviewed release workflows.
* Reproducible build practices.
* Secure CI/CD permissions.

Provenance improves transparency but does not guarantee that the package itself is free from vulnerabilities or malicious code.

# 🗁 Dependency Updates and Security

Outdated dependencies can contain known security vulnerabilities.

Inspect outdated packages:

```bash
npm outdated
```

Inspect the dependency tree:

```bash
npm ls
```

Update compatible dependency versions:

```bash
npm update
```

Review available security fixes:

```bash
npm audit
```

Attempt compatible security updates:

```bash
npm audit fix
```

Always test after dependency updates:

```bash
npm test
npm run build
```

# 🗁 Pinning Dependency Versions

Dependency version ranges affect which versions npm can resolve.

Example:

```json
{
  "dependencies": {
    "express": "^5.0.0",
    "axios": "~1.7.0",
    "lodash": "4.17.21"
  }
}
```

Version range behavior:

| Range | Meaning |
|---|---|
| `^5.0.0` | Compatible releases below `6.0.0` |
| `~1.7.0` | Compatible patch releases below `1.8.0` |
| `4.17.21` | Exact version |

Exact version pinning can improve control over dependency selection, but it does not automatically make a dependency secure.

A lockfile is still important because it records the resolved dependency tree.

# 🗁 Using Overrides for Vulnerable Dependencies

Npm supports the `overrides` property to replace dependency versions in the dependency tree.

Example:

```json
{
  "overrides": {
    "some-vulnerable-package": "2.5.1"
  }
}
```

This can be useful when a transitive dependency has a security issue and the parent package has not yet updated its dependency range.

Another example:

```json
{
  "overrides": {
    "parent-package": {
      "some-vulnerable-package": "2.5.1"
    }
  }
}
```

Apply overrides carefully.

Potential problems:

* API incompatibility.
* Unsupported dependency combinations.
* Unexpected runtime behavior.
* Broken assumptions in parent packages.

After applying an override:

```bash
npm install
npm ls some-vulnerable-package
npm test
```

Verify that the resulting dependency tree works correctly.

# 🗁 Protecting Secrets

Sensitive information should never be included in published package files.

Examples:

* API keys.
* Database passwords.
* Access tokens.
* Private certificates.
* SSH keys.
* Cloud credentials.
* Internal configuration files.

Example `.gitignore`:

```text
node_modules/
.env
.env.*
!.env.example
coverage/
dist/
*.log
```

Example `.npmignore`:

```text
.env
.env.*
tests/
coverage/
*.log
```

The correct exclusion strategy depends on the package's `files` configuration and build process.

Inspect the actual package archive:

```bash
npm pack --dry-run
```

Remember that ignoring a secret file does not remove it from Git history if it was committed previously.

If a credential is exposed, revoke or rotate it immediately.

# 🗁 Secure CI/CD Pipelines

CI/CD pipelines can access source code, package registries, cloud infrastructure, and deployment credentials.

A compromised workflow can therefore affect the entire software supply chain.

Security practices:

* Use protected branches.
* Review workflow modifications.
* Pin third-party GitHub Actions to trusted commit SHAs where practical.
* Restrict workflow permissions.
* Protect publishing secrets.
* Separate testing credentials from production credentials.
* Require approval for sensitive release operations.
* Use trusted publishing when supported.
* Avoid executing untrusted pull-request code with privileged secrets.

Example workflow permissions:

```yaml
name: Package Validation

on:
  pull_request:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Audit dependencies
        run: npm audit --audit-level=high

      - name: Run tests
        run: npm test

      - name: Build
        run: npm run build
```

This is a basic validation workflow. Production publishing should use a separate, carefully permissioned release workflow.

# 🗁 Software Composition Analysis

Software Composition Analysis (SCA) identifies and evaluates third-party dependencies used by an application.

SCA tools can help identify:

* Known vulnerabilities.
* Outdated dependencies.
* License risks.
* Transitive dependency relationships.
* Malicious or suspicious packages.
* Dependency policy violations.

Npm provides basic auditing through:

```bash
npm audit
```

Additional ecosystem tools may provide broader dependency analysis and security monitoring.

# 🗁 Security Audit Workflow

A practical dependency security workflow:

```mermaid id="t6s0wh"
flowchart TD
    A["Start security review"] --> B["Inspect package.json"]
    B --> C["Review package-lock.json"]
    C --> D["Run npm audit"]
    D --> E{"Vulnerabilities found?"}
    E -->|No| F["Run tests and build"]
    E -->|Yes| G["Evaluate severity and exposure"]
    G --> H["Apply compatible fixes"]
    H --> I["Review dependency changes"]
    I --> J["Run tests and build"]
    J --> K{"Problems remain?"}
    K -->|Yes| L["Investigate manual remediation"]
    K -->|No| F
    L --> D
    F --> M["Record security review"]
```

# 🗁 Troubleshooting NPM Security Issues

**NPM audit reports vulnerabilities**

Run:

```bash
npm audit
```

Inspect the affected dependency:

```bash
npm explain package-name
```

Try compatible fixes:

```bash
npm audit fix
```

If no automatic fix is available, investigate the advisory and update the affected package deliberately.

**NPM audit fix introduces breaking changes**

Review the changes:

```bash
git diff package.json package-lock.json
```

Run:

```bash
npm test
npm run build
```

If necessary, revert the update and plan a compatible upgrade.

Do not blindly use `--force`.

**Installation executes unexpected scripts**

Inspect dependency manifests and lifecycle scripts.

Temporarily suppress installation scripts:

```bash
npm ci --ignore-scripts
```

Identify which packages require installation-time build steps before deciding whether to enable scripts selectively.

**Authentication token is exposed**

Take these steps:

1. Revoke the exposed token.
2. Generate a replacement with minimum required permissions.
3. Update affected CI/CD secrets.
4. Inspect repository history and logs.
5. Review package publishing activity.
6. Investigate possible unauthorized access.

Removing a token from the latest commit does not invalidate the exposed credential.

**Package contains an unexpected file**

Inspect:

```bash
npm pack --dry-run
```

Review:

* `files`.
* `.npmignore`.
* Build output.
* Generated artifacts.
* Package lifecycle scripts.

Correct the packaging configuration and generate a new package version if an already-published release is affected.

**Dependency source is unexpected**

Inspect the lockfile:

```bash
grep -n '"resolved"' package-lock.json
```

Review registry configuration:

```bash
npm config get registry
```

Check for unexpected registry URLs and package sources.

**CI security audit fails**

Run the audit locally:

```bash
npm audit
```

Inspect the reported dependency path and determine whether the vulnerability affects the production dependency tree.

Fix the issue, update the lockfile, and rerun CI validation.

# 🗁 NPM Security Best Practices

1. Run dependency audits regularly.
2. Keep direct and transitive dependencies updated.
3. Commit and review `package-lock.json`.
4. Use `npm ci` in CI environments.
5. Verify unfamiliar packages before installation.
6. Review package lifecycle scripts.
7. Use `--ignore-scripts` when installation scripts are unnecessary and suppression is appropriate.
8. Protect npm accounts with strong authentication.
9. Use narrowly scoped publishing credentials.
10. Prefer trusted publishing where supported.
11. Never commit authentication tokens or secrets.
12. Inspect package contents before publication.
13. Use dependency overrides only when compatibility is verified.
14. Restrict CI/CD permissions.
15. Monitor dependency advisories.
16. Document security updates and remediation decisions.
17. Remove abandoned or unnecessary dependencies.
18. Use provenance to improve package supply-chain transparency.
19. Investigate unexpected registry and lockfile changes.
20. Treat dependency updates as changes that require testing.

# 🗁 Exercises

1. Create a Node.js project with several direct dependencies.
2. Install dependencies and generate a lockfile.
3. Run `npm audit` and examine the report.
4. Use `npm explain` to investigate a transitive dependency.
5. Run `npm audit --omit=dev` and compare the results.
6. Configure an audit severity threshold.
7. Apply `npm audit fix` and inspect the lockfile changes.
8. Create a project-level `.npmrc` without storing credentials.
9. Configure a secret using environment-variable substitution.
10. Install a package with `--ignore-scripts` and examine the differences.
11. Inspect package lifecycle scripts before installation.
12. Configure a CI workflow that runs dependency audits.
13. Review a package archive for accidentally included files.
14. Create a dependency override in a test project.
15. Document a security remediation workflow for your application.

# 🗁 Quick Reference

| Command | Description |
|---|---|
| `npm audit` | Audit project dependencies |
| `npm audit --json` | Generate JSON audit output |
| `npm audit --omit=dev` | Audit without development dependencies |
| `npm audit --audit-level=high` | Fail at high or critical severity |
| `npm audit fix` | Apply compatible vulnerability fixes |
| `npm audit fix --force` | Attempt fixes that may include breaking changes |
| `npm outdated` | List outdated packages |
| `npm update` | Update dependencies within permitted ranges |
| `npm ls` | Inspect dependency tree |
| `npm explain package-name` | Explain why a dependency exists |
| `npm ci` | Install from the lockfile |
| `npm ci --ignore-scripts` | Install without lifecycle scripts |
| `npm view package-name` | Inspect package metadata |
| `npm pack --dry-run` | Preview package contents |
| `npm whoami` | Check authenticated npm account |
| `npm config get registry` | Display configured registry |
| `npm config get script-shell` | Display configured script shell |

NPM security is an ongoing engineering responsibility. Regular auditing, controlled dependency updates, secure authentication, careful package inspection, and protected CI/CD workflows help reduce risks throughout the Node.js software supply chain.
