# pnpm Security

Package security is a critical part of modern JavaScript development. Applications depend on direct and transitive packages, build tools, plugins, and other external components. A vulnerability or compromise in any dependency can affect the entire application.

pnpm provides several features that help manage dependency security, including:

* Strict dependency isolation through its virtual store.
* Lockfile integrity and reproducible installations.
* Dependency auditing.
* Registry configuration and authentication.
* Control over dependency lifecycle scripts.
* Workspace dependency management.

These features reduce risk, but they do not replace secure development practices, code review, CI/CD protections, and vulnerability monitoring.

# 🗁 Understanding Supply-Chain Security

Software supply-chain security protects the components, tools, infrastructure, and processes used to build and distribute software.

A JavaScript project may depend on hundreds or thousands of packages. Each dependency introduces another potential security risk.

Common threats include:

| Threat | Description |
|---|---|
| Malicious packages | Packages intentionally designed to steal data or execute harmful code. |
| Typosquatting | Attackers publish packages with names similar to popular packages. |
| Dependency confusion | A public package with the same name as an internal package is installed accidentally. |
| Compromised maintainers | An attacker gains access to a legitimate maintainer account. |
| Malicious lifecycle scripts | Installation scripts execute unwanted commands. |
| Compromised registries | A package registry or its infrastructure is compromised. |
| Lockfile tampering | Dependency resolution information is modified to introduce an unwanted package. |
| Vulnerable dependencies | Legitimate packages contain exploitable security vulnerabilities. |

# 🗁 Dependency Security Model

pnpm stores package files in a content-addressable store and links dependencies into project-specific structures.

Its virtual store helps enforce dependency isolation by making packages accessible according to the dependency graph rather than exposing every installed package as a direct dependency.

However, this isolation is not a complete security sandbox.

A malicious package may still execute code through lifecycle scripts, application imports, build tools, or compromised dependencies.

```mermaid
flowchart TD
    A["Application"] --> B["Direct Dependencies"]
    B --> C["Transitive Dependencies"]
    C --> D["pnpm Virtual Store"]
    D --> E["Content-Addressable Store"]
    E --> F["Installed Packages"]
    F --> G["Application Runtime"]
    F --> H["Build and Lifecycle Scripts"]
    H --> I["Potential Security Risks"]
```

# 🗁 Inspecting Dependencies

Before updating or auditing dependencies, understand which packages are installed and why they exist.

List installed dependencies:

```bash
pnpm list
```

Show the dependency tree:

```bash
pnpm list --depth Infinity
```

Inspect production dependencies:

```bash
pnpm list --prod
```

Inspect development dependencies:

```bash
pnpm list --dev
```

Find why a package is installed:

```bash
pnpm why lodash
```

Inspect outdated dependencies:

```bash
pnpm outdated
```

These commands help identify unnecessary packages, outdated dependencies, and unexpected transitive dependencies.

# 🗁 Dependency Auditing

Dependency auditing identifies known security vulnerabilities in installed packages.

Run an audit:

```bash
pnpm audit
```

The command checks dependency information against vulnerability advisories available through the configured registry.

Audit production dependencies only:

```bash
pnpm audit --prod
```

Use a severity threshold when supported by the installed pnpm version:

```bash
pnpm audit --audit-level high
```

Severity levels commonly include:

| Severity | Meaning |
|---|---|
| Low | Limited impact or difficult exploitation. |
| Moderate | Meaningful risk under certain conditions. |
| High | Significant vulnerability requiring prompt attention. |
| Critical | Severe vulnerability requiring urgent investigation. |

An audit result should be evaluated in context. Consider:

* Whether the vulnerable code is reachable.
* Whether the affected package is used in production.
* Whether an exploit exists.
* Whether a patched version is available.
* Whether the vulnerability affects the application's configuration.

Do not treat a successful audit as proof that an application is completely secure.

# 🗁 Remediating Vulnerabilities

When an audit identifies a vulnerability, first inspect the affected dependency.

```bash
pnpm audit
pnpm why vulnerable-package
pnpm outdated
```

Update a specific dependency:

```bash
pnpm update vulnerable-package
```

Update a dependency to a particular version:

```bash
pnpm add vulnerable-package@2.5.0
```

If the vulnerability exists in a transitive dependency, determine which direct dependency introduces it.

```bash
pnpm why vulnerable-package
```

Updating the parent dependency may resolve the issue.

Use automatic remediation cautiously:

```bash
pnpm audit --fix
```

Depending on the pnpm version and available remediation, this command may update dependency resolutions. Review the resulting changes to `package.json` and `pnpm-lock.yaml`, run tests, and verify that the application still works.

Never merge automated dependency changes without reviewing them.

# 🗁 Keeping Dependencies Updated

Outdated dependencies may contain known vulnerabilities or lack important security fixes.

Check available updates:

```bash
pnpm outdated
```

Update dependencies within the version ranges already declared in `package.json`:

```bash
pnpm update
```

Update one dependency:

```bash
pnpm update express
```

Update a dependency to a specific version:

```bash
pnpm update express@4.21.2
```

Update all dependencies to their latest versions, including versions outside their declared ranges:

```bash
pnpm update --latest
```

Use `--latest` carefully because it may introduce major-version upgrades and breaking changes.

A safer update workflow is:

1. Review outdated packages.
2. Identify security-related updates.
3. Update a small group of related dependencies.
4. Inspect the lockfile changes.
5. Run automated tests.
6. Build the application.
7. Deploy through the normal release process.

# 🗁 Lockfile Security

The `pnpm-lock.yaml` file records the resolved dependency graph and package integrity information.

It helps ensure that developers and CI environments install consistent dependency versions.

Commit the lockfile:

```bash
git add package.json pnpm-lock.yaml
git commit -m "chore: update dependencies"
```

Use a frozen lockfile during CI:

```bash
pnpm install --frozen-lockfile
```

A frozen installation prevents pnpm from silently changing the lockfile when the dependency manifest and lockfile are inconsistent.

Review lockfile changes carefully:

```bash
git diff -- package.json pnpm-lock.yaml
```

Look for:

* Unexpected package additions.
* Unexplained version changes.
* New registry URLs.
* Unexpected dependency sources.
* Changes to package integrity metadata.
* Unexpected changes to transitive dependencies.

Never accept an unexplained lockfile change simply because the installation succeeds.

# 🗁 Pinning the pnpm Version

Different pnpm versions may behave differently when resolving, installing, and executing dependencies.

Specify the intended package manager version in `package.json`:

```json
{
  "packageManager": "pnpm@10.0.0"
}
```

Replace the example version with the version tested by your project.

Corepack can use the project's `packageManager` field to select the appropriate package manager version.

Enable Corepack where it is available:

```bash
corepack enable
```

Check the active pnpm version:

```bash
pnpm --version
```

Pinning the package manager version helps reduce unexpected differences between local development and CI environments.

# 🗁 Registry Configuration

npm-compatible registries host and distribute JavaScript packages.

The default public registry is:

```text
https://registry.npmjs.org/
```

Inspect the configured registry:

```bash
pnpm config get registry
```

Set a registry:

```bash
pnpm config set registry https://registry.npmjs.org/
```

Project-level registry configuration can be stored in `.npmrc`.

```ini
registry=https://registry.npmjs.org/
```

A project can also use different registries for different package scopes.

```ini
registry=https://registry.npmjs.org/

@company:registry=https://npm.company.example/
```

This configuration directs packages under the `@company` scope to the private registry.

# 🗁 Registry Authentication

Private registries often require authentication tokens.

Avoid placing real credentials directly in `.npmrc`.

Use an environment variable:

```ini
//npm.company.example/:_authToken=${NPM_TOKEN}
```

Provide the token through the environment:

```bash
export NPM_TOKEN="your-token-value"
```

On CI platforms, store the token in the platform's secret manager and expose it only to the jobs that require it.

A secure configuration should:

* Use read-only tokens when publishing is unnecessary.
* Restrict token permissions.
* Set token expiration where possible.
* Rotate credentials periodically.
* Avoid printing tokens in logs.
* Never commit actual credentials.

# 🗁 Preventing Dependency Confusion

Dependency confusion occurs when a package manager retrieves an unintended public package instead of an internal package.

For example, a company may use:

```text
@company/internal-utils
```

Configure the private scope explicitly:

```ini
@company:registry=https://npm.company.example/
```

Use the workspace protocol for internal workspace dependencies:

```json
{
  "dependencies": {
    "@company/shared": "workspace:*"
  }
}
```

This tells pnpm to resolve the dependency from the local workspace rather than treating it as an ordinary registry dependency.

Additional protections include:

* Reserve internal package names in the public registry where appropriate.
* Use scoped package names.
* Restrict private registry access.
* Review package publishing configuration.
* Avoid ambiguous package names.
* Monitor registry configuration changes.

# 🗁 Lifecycle Script Security

Packages can define lifecycle scripts in their `package.json`.

For example:

```json
{
  "scripts": {
    "preinstall": "node scripts/preinstall.js",
    "install": "node scripts/install.js",
    "postinstall": "node scripts/postinstall.js"
  }
}
```

These scripts may execute during dependency installation.

A compromised package could use lifecycle scripts to access files, environment variables, or other resources available to the installation process.

Inspect dependencies that require installation scripts before allowing them to execute.

# 🗁 Controlling Build Scripts

Modern pnpm versions provide controls for approving dependency build scripts.

In pnpm versions that support the approval workflow, run:

```bash
pnpm approve-builds
```

Review the packages requesting build-script execution and approve only those that are expected and trusted.

Depending on the pnpm version and configuration, approved packages can be recorded through settings such as:

```yaml
onlyBuiltDependencies:
  - esbuild
  - sharp
```

The exact configuration location and supported settings depend on the pnpm version.

Some pnpm versions also support recording packages whose build scripts should remain blocked:

```yaml
ignoredBuiltDependencies:
  - unwanted-build-package
```

Review the generated configuration rather than copying package names blindly.

Rebuild a dependency when necessary:

```bash
pnpm rebuild esbuild
```

For a stricter installation, scripts can be disabled:

```bash
pnpm install --ignore-scripts
```

However, disabling scripts may break packages that need native compilation or generated files.

Use this option only when the application and its dependencies have been tested under that installation mode.

# 🗁 Package Publishing Security

Publishing packages introduces additional security responsibilities.

For packages that should never be published, set:

```json
{
  "private": true
}
```

For packages intended for publication, define the expected publishing destination and access level:

```json
{
  "name": "@company/shared",
  "version": "1.0.0",
  "publishConfig": {
    "access": "restricted",
    "registry": "https://npm.company.example/"
  }
}
```

Review the package contents before publishing:

```bash
pnpm pack
```

Use the `files` field to control which files are included in the published package:

```json
{
  "files": [
    "dist",
    "README.md",
    "LICENSE"
  ]
}
```

Check the package archive for:

* Environment files.
* Private keys.
* Authentication tokens.
* Internal configuration.
* Source files that should not be distributed.
* Unnecessary development artifacts.

Publish only through a trusted release workflow:

```bash
pnpm publish
```

Use protected publishing credentials and restrict who can release packages.

# 🗁 Workspace Security

Monorepos can contain many packages with different permissions and responsibilities.

A compromised dependency in one workspace package may affect other packages through shared tooling or build processes.

Recommended practices:

* Use `workspace:*` for internal workspace dependencies.
* Keep package ownership clear.
* Review dependency changes across the entire workspace.
* Avoid unnecessary shared dependencies.
* Restrict publishing permissions.
* Mark non-publishable packages as private.
* Use frozen lockfile installations in CI.

Example workspace structure:

```text
monorepo/
├── apps/
│   ├── web/
│   └── api/
├── packages/
│   ├── shared/
│   └── ui/
├── package.json
├── pnpm-workspace.yaml
└── pnpm-lock.yaml
```

A workspace package should declare its internal dependency explicitly:

```json
{
  "dependencies": {
    "@company/shared": "workspace:*"
  }
}
```

# 🗁 CI/CD Security

Continuous integration environments often have access to source code, package registries, deployment credentials, and other sensitive resources.

A compromised dependency or workflow can exploit these permissions.

A secure CI pipeline should:

* Use `pnpm install --frozen-lockfile`.
* Run dependency audits.
* Use a pinned pnpm version.
* Limit access to secrets.
* Avoid exposing secrets to untrusted pull requests.
* Pin third-party CI actions to reviewed commit SHAs.
* Protect release branches.
* Restrict publishing permissions.
* Keep deployment credentials separate from build credentials.

Example GitHub Actions workflow:

```yaml
name: Dependency Security

on:
  push:
    branches:
      - main
  pull_request:

permissions:
  contents: read

jobs:
  security:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Enable Corepack
        run: corepack enable

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Run dependency audit
        run: pnpm audit --audit-level high

      - name: Run tests
        run: pnpm test
```

For production workflows, pin third-party actions to verified full commit SHAs instead of relying only on mutable version tags. Also ensure that untrusted pull requests cannot access publishing or deployment secrets.

# 🗁 Vulnerability Response Workflow

A consistent response process helps teams handle vulnerabilities without introducing unnecessary changes.

```mermaid
flowchart TD
    A["Run Dependency Audit"] --> B["Identify Vulnerability"]
    B --> C["Inspect Affected Package"]
    C --> D["Determine Impact"]
    D --> E{"Patch Available?"}
    E -->|Yes| F["Update Dependency"]
    E -->|No| G["Evaluate Mitigation"]
    F --> H["Review Lockfile Changes"]
    G --> H
    H --> I["Run Tests and Security Checks"]
    I --> J{"Validation Successful?"}
    J -->|Yes| K["Merge and Deploy"]
    J -->|No| L["Investigate and Correct"]
    L --> I
    K --> M["Monitor Application"]
```

# 🗁 Example Secure Project Configuration

A basic project configuration can combine package-manager pinning, private registry configuration, and dependency scripts.

`package.json`:

```json
{
  "name": "secure-node-app",
  "version": "1.0.0",
  "private": true,
  "packageManager": "pnpm@10.0.0",
  "scripts": {
    "dev": "node src/index.js",
    "test": "node --test",
    "audit": "pnpm audit",
    "build": "node scripts/build.js"
  },
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

`.npmrc`:

```ini
registry=https://registry.npmjs.org/

@company:registry=https://npm.company.example/

//npm.company.example/:_authToken=${NPM_TOKEN}
```

`.gitignore`:

```gitignore
.env
.env.*
!.env.example

.npmrc.local
```

Do not ignore the project's shared `.npmrc` automatically if it contains necessary non-secret registry configuration. Keep actual credentials outside committed files.

# 🗁 Troubleshooting Security Issues

**Dependency audit fails**

Possible causes:

* The configured registry does not provide audit information.
* Network access is unavailable.
* The registry requires authentication.
* The audit endpoint is temporarily unavailable.

Check the registry:

```bash
pnpm config get registry
```

Retry after verifying registry access and authentication.

**Frozen lockfile installation fails**

The dependency manifest and lockfile may be inconsistent.

Inspect the changes:

```bash
git diff -- package.json pnpm-lock.yaml
```

Regenerate the lockfile intentionally in a development environment:

```bash
pnpm install
```

Review and commit the resulting changes before running frozen installation again.

**A dependency build script is blocked**

Inspect the dependency and its installation requirements.

```bash
pnpm why package-name
```

If the package is trusted and requires a build script, use the supported pnpm approval workflow for your installed version.

**Private registry authentication fails**

Check whether the token exists:

```bash
test -n "$NPM_TOKEN" && echo "Token configured" || echo "Token missing"
```

Verify the registry URL, token scope, expiration, and access permissions. Never print the token itself.

**Unexpected dependency version appears**

Inspect the dependency tree:

```bash
pnpm why package-name
pnpm list package-name --depth Infinity
```

Review `package.json`, workspace configuration, registry settings, and `pnpm-lock.yaml`.

# 🗁 Security Best Practices

Follow these practices consistently:

* Commit `pnpm-lock.yaml`.
* Use frozen lockfile installations in CI.
* Pin the pnpm version.
* Run dependency audits regularly.
* Review transitive dependency changes.
* Update vulnerable packages promptly.
* Use scoped registries for private packages.
* Keep authentication tokens in secret managers.
* Restrict lifecycle scripts where practical.
* Approve dependency build scripts deliberately.
* Review package contents before publishing.
* Protect CI/CD secrets and publishing permissions.
* Avoid blindly applying automated dependency fixes.
* Monitor security advisories affecting critical dependencies.
* Remove unused dependencies.

# 🗁 Practical Exercises

1. Run `pnpm audit` and inspect the reported vulnerabilities.
2. Use `pnpm why` to identify the dependency path of a vulnerable package.
3. Run `pnpm outdated` and identify packages requiring updates.
4. Update one dependency and inspect the lockfile diff.
5. Configure a project-level public registry in `.npmrc`.
6. Create a scoped registry configuration for a fictional private organization.
7. Configure an environment-based registry authentication token.
8. Inspect dependencies that request lifecycle script execution.
9. Configure a frozen-lockfile installation in a CI workflow.
10. Create a secure package publishing configuration for a private workspace package.

# 🗁 Quick Reference

| Command | Purpose |
|---|---|
| `pnpm audit` | Check dependencies for known vulnerabilities. |
| `pnpm audit --prod` | Audit production dependencies. |
| `pnpm audit --fix` | Attempt automated vulnerability remediation. |
| `pnpm outdated` | List outdated dependencies. |
| `pnpm update` | Update dependencies within declared ranges. |
| `pnpm why package` | Explain why a package is installed. |
| `pnpm list` | Display installed dependencies. |
| `pnpm install --frozen-lockfile` | Install without changing the lockfile. |
| `pnpm install --ignore-scripts` | Install without running lifecycle scripts. |
| `pnpm approve-builds` | Review dependency build-script approvals where supported. |
| `pnpm rebuild package` | Rebuild a dependency. |
| `pnpm pack` | Create a package archive for inspection. |
| `pnpm publish` | Publish a package. |
| `pnpm --version` | Display the active pnpm version. |

# 🗁 Conclusion

pnpm provides useful dependency-management and installation controls, but package security requires a broader approach.

A secure project combines:

* Trusted package sources.
* Reviewed dependency updates.
* Lockfile integrity.
* Controlled lifecycle scripts.
* Secure registry authentication.
* Automated vulnerability auditing.
* Protected CI/CD workflows.
* Careful package publishing.

Treat every dependency as part of your software supply chain. Regular inspection, controlled updates, and reproducible installations help reduce the risk of compromised or vulnerable packages.
