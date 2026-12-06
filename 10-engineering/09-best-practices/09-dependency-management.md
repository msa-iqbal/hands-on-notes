# Dependency Management

Dependency management is the process of identifying, installing, configuring, updating, securing, and maintaining the external libraries, frameworks, packages, and tools that a software project relies on.

Modern software rarely operates independently. Applications use dependencies for functionality such as:

* HTTP communication
* Database access
* Authentication and authorization
* Logging
* Data validation
* Testing
* Build automation
* User interface development
* Cloud service integration

Effective dependency management ensures that these external components remain compatible, secure, reproducible, and maintainable throughout the software lifecycle.

# 🗁 What Is a Software Dependency?

A software dependency is an external component required by an application or another software component to perform its intended functionality.

For example, a Node.js application may use:

```json
{
  "dependencies": {
    "express": "^5.1.0",
    "pg": "^8.16.0",
    "zod": "^4.0.0"
  }
}
```

In this example:

* `express` provides HTTP application functionality.
* `pg` provides PostgreSQL connectivity.
* `zod` provides schema validation.

The application depends on these packages to implement specific features.

### 🖆 Dependency Relationship

```mermaid
flowchart TD
    A["Application"] --> B["Express"]
    A --> C["PostgreSQL Driver"]
    A --> D["Validation Library"]
    B --> E["Transitive Dependency"]
    C --> F["Transitive Dependency"]
    D --> G["Transitive Dependency"]
```

# 🗁 Types of Dependencies

Dependencies can be classified according to their purpose and relationship with the application.

### 🖆 Direct Dependencies

Direct dependencies are packages explicitly declared by a project.

Example:

```json
{
  "dependencies": {
    "express": "^5.1.0",
    "pg": "^8.16.0"
  }
}
```

The application directly uses these packages.

### 🖆 Transitive Dependencies

Transitive dependencies are packages required by other dependencies.

For example:

```text
Application
└── Express
    ├── Router Package
    ├── Middleware Package
    └── Utility Package
```

The application may not import these lower-level packages directly, but they are still part of its dependency graph.

### 🖆 Development Dependencies

Development dependencies are packages required during development, testing, linting, or building but not necessarily at application runtime.

Examples:

* TypeScript
* ESLint
* Prettier
* Jest
* Vitest
* Testing Library

Example:

```bash
npm install --save-dev typescript eslint prettier vitest
```

### 🖆 Peer Dependencies

Peer dependencies describe compatibility requirements between a package and another package expected to be provided by the consuming project.

They are common in plugin and framework ecosystems.

Example:

```json
{
  "peerDependencies": {
    "react": "^18.0.0 || ^19.0.0"
  }
}
```

A React component library may declare React as a peer dependency rather than bundling its own independent React runtime.

### 🖆 Optional Dependencies

Optional dependencies are packages that a project can use when available but that are not essential for every installation or environment.

Example:

```json
{
  "optionalDependencies": {
    "some-platform-specific-package": "^2.0.0"
  }
}
```

Application code must handle the possibility that an optional dependency is unavailable.

### 🖆 Runtime and Build-Time Dependencies

| Type | Purpose | Example |
|---|---|---|
| Runtime | Required while the application runs | Express |
| Development | Required for development tasks | ESLint |
| Build-time | Required to compile or bundle software | TypeScript |
| Test-time | Required to execute tests | Vitest |
| Peer | Expected from the consuming environment | React peer dependency |
| Optional | Used when available | Optional native package |

Some packages can belong to more than one practical category depending on the project's build and deployment model.

# 🗁 Dependency Manifest Files

A dependency manifest describes the packages and configuration required by a project.

Different ecosystems use different manifest formats.

| Ecosystem | Manifest | Lockfile |
|---|---|---|
| Node.js / npm | `package.json` | `package-lock.json` |
| Yarn | `package.json` | `yarn.lock` |
| pnpm | `package.json` | `pnpm-lock.yaml` |
| Python | `pyproject.toml` | Tool-dependent lockfile |
| PHP Composer | `composer.json` | `composer.lock` |
| Ruby Bundler | `Gemfile` | `Gemfile.lock` |
| Rust Cargo | `Cargo.toml` | `Cargo.lock` |
| .NET | Project files and package references | `packages.lock.json` when enabled |
| Java Maven | `pom.xml` | Dependency-resolution configuration |
| Java Gradle | Build scripts | Dependency locking when enabled |

A manifest describes dependency requirements, while a lockfile records a resolved dependency selection.

### 🖆 Example: package.json

```json
{
  "name": "engineering-api",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js",
    "test": "vitest run"
  },
  "dependencies": {
    "express": "^5.1.0",
    "pg": "^8.16.0"
  },
  "devDependencies": {
    "@types/express": "^5.0.0",
    "@types/node": "^22.0.0",
    "tsx": "^4.0.0",
    "typescript": "^5.0.0",
    "vitest": "^3.0.0"
  }
}
```

This manifest separates application runtime packages from development tooling.

The example versions illustrate the format; choose versions compatible with the project's runtime and current package ecosystem.

# 🗁 Package Managers

A package manager automates dependency installation, resolution, updating, removal, and package metadata management.

### 🖆 npm

npm is the default package manager distributed with Node.js.

Common commands:

```bash
# Initialize a project
npm init -y

# Install a dependency
npm install express

# Install a development dependency
npm install --save-dev typescript

# Remove a dependency
npm uninstall express

# List installed dependencies
npm list

# Check outdated dependencies
npm outdated

# Install exact versions from the lockfile
npm ci
```

### 🖆 Yarn

Yarn is an alternative package manager for JavaScript projects.

Common commands:

```bash
# Initialize a project
yarn init

# Install a dependency
yarn add express

# Install a development dependency
yarn add --dev typescript

# Remove a dependency
yarn remove express

# Install dependencies
yarn install
```

### 🖆 pnpm

pnpm is a package manager that uses a content-addressable store and a project-level dependency layout.

Common commands:

```bash
# Initialize a project
pnpm init

# Install a dependency
pnpm add express

# Install a development dependency
pnpm add -D typescript

# Remove a dependency
pnpm remove express

# Install dependencies
pnpm install
```

### 🖆 Package Manager Comparison

| Feature | npm | Yarn | pnpm |
|---|---|---|---|
| JavaScript ecosystem | Yes | Yes | Yes |
| Lockfile | `package-lock.json` | `yarn.lock` | `pnpm-lock.yaml` |
| Workspace support | Yes | Yes | Yes |
| Strict dependency isolation | Standard npm layout | Depends on configuration | Yes, by default |
| Shared package storage | npm cache | Yarn cache | Content-addressable store |

The best choice depends on team conventions, workspace requirements, compatibility, and CI/CD infrastructure.

# 🗁 Semantic Versioning

Semantic Versioning (SemVer) is a versioning convention used to communicate the nature of changes in software releases.

The standard version format is:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
2.4.7
```

### 🖆 Version Components

| Component | Meaning |
|---|---|
| MAJOR | Incompatible API changes |
| MINOR | Backward-compatible functionality |
| PATCH | Backward-compatible bug fixes |

### 🖆 Version Examples

```text
1.0.0
1.1.0
1.1.1
2.0.0
```

Interpretation:

* `1.0.0` represents an initial stable release.
* `1.1.0` adds backward-compatible functionality.
* `1.1.1` fixes bugs without introducing incompatible changes.
* `2.0.0` introduces breaking changes.

### 🖆 Pre-release Versions

Pre-release versions can communicate that a release is not yet a final stable version.

Examples:

```text
2.0.0-alpha.1
2.0.0-beta.2
2.0.0-rc.1
```

Common labels include:

* Alpha
* Beta
* Release candidate

Pre-release versions have lower precedence than the corresponding normal release version.

# 🗁 Version Range Operators

Package managers use version ranges to determine which package versions are acceptable.

Common npm range operators include:

| Operator | Example | Meaning |
|---|---|---|
| Exact | `1.2.3` | Only version 1.2.3 |
| Caret | `^1.2.3` | Compatible with the specified version under SemVer rules |
| Tilde | `~1.2.3` | Allows patch-level updates within the same minor version |
| Greater than | `>1.2.3` | Versions greater than 1.2.3 |
| Greater than or equal | `>=1.2.3` | Versions greater than or equal to 1.2.3 |
| Range | `>=1.2.0 <2.0.0` | Versions within the specified boundaries |

### 🖆 Caret Range

```json
{
  "dependencies": {
    "express": "^5.1.0"
  }
}
```

For a non-zero major version, `^5.1.0` permits compatible versions at or above `5.1.0` but below `6.0.0`.

Caret behavior is more restrictive for `0.x` versions because those versions are commonly treated as having less stable compatibility guarantees.

### 🖆 Tilde Range

```json
{
  "dependencies": {
    "example-package": "~1.2.3"
  }
}
```

This permits versions at or above `1.2.3` but below `1.3.0`.

### 🖆 Exact Version

```json
{
  "dependencies": {
    "example-package": "1.2.3"
  }
}
```

An exact version range prevents normal range-based updates for that dependency.

However, reproducible installations should still use a lockfile.

# 🗁 Dependency Lockfiles

A lockfile records the resolved versions of dependencies, including transitive dependencies and relevant package metadata.

It helps ensure that developers and automated environments install consistent dependency trees.

### 🖆 Why Lockfiles Matter

Without a lockfile, two installations using the same manifest may resolve different compatible dependency versions at different times.

This can produce:

* Different runtime behavior
* Unexpected bugs
* Inconsistent test results
* Deployment differences
* Difficult debugging

### 🖆 Example

```text
Project
├── package.json
├── package-lock.json
├── src/
└── tests/
```

### 🖆 Reproducible Installation

For npm:

```bash
npm ci
```

`npm ci` installs dependencies according to the lockfile and is intended for clean, reproducible installations.

For Yarn and pnpm, use the corresponding immutable or frozen-lockfile installation mode supported by the selected version.

### 🖆 Lockfile Best Practices

* Commit the lockfile to version control for applications.
* Update it through the package manager.
* Review lockfile changes during code review.
* Use reproducible installation commands in CI/CD.
* Avoid manually editing resolved package entries.
* Keep the package manager version consistent across environments.

Libraries may have different lockfile policies because downstream consumers resolve the library's dependencies in their own environments.

# 🗁 Dependency Resolution

Dependency resolution is the process of selecting package versions that satisfy the requirements of a project's dependencies.

A dependency graph may contain several versions of the same package.

Example:

```text
Application
├── Package A
│   └── Utility X v1.0
└── Package B
    └── Utility X v2.0
```

The package manager must determine how to install these versions while satisfying dependency constraints.

### 🖆 Dependency Graph

```mermaid
flowchart TD
    A["Application"] --> B["Package A"]
    A --> C["Package B"]
    B --> D["Utility X v1"]
    C --> E["Utility X v2"]
    B --> F["Shared Library"]
    C --> F
```

### 🖆 Dependency Conflicts

A dependency conflict occurs when packages require incompatible versions or constraints of another dependency.

Potential causes include:

* Incompatible peer dependencies
* Conflicting version ranges
* Unsupported runtime versions
* Different framework versions
* Breaking changes

### 🖆 Resolving Conflicts

A practical resolution process:

1. Identify the conflicting packages.
2. Inspect their version requirements.
3. Check package compatibility.
4. Upgrade or downgrade the affected packages.
5. Review peer dependency requirements.
6. Regenerate the lockfile.
7. Run the complete test suite.
8. Verify the application build.

Avoid forcing incompatible dependency combinations without understanding the resulting runtime behavior.

# 🗁 Dependency Updates

Dependencies should be reviewed and updated regularly.

Updates can provide:

* Security fixes
* Bug fixes
* Performance improvements
* New features
* Compatibility improvements
* Maintenance of supported versions

However, updates can also introduce breaking changes or regressions.

### 🖆 Checking Outdated Packages

```bash
npm outdated
```

This command reports packages with newer versions available according to their configured version ranges and registry information.

### 🖆 Updating Dependencies

```bash
# Update compatible dependency versions
npm update

# Inspect available package information
npm view express versions

# Install a specific version
npm install express@5.1.0
```

### 🖆 Update Strategy

```mermaid
flowchart TD
    A["Review Dependencies"] --> B["Identify Available Updates"]
    B --> C["Check Changelogs"]
    C --> D["Assess Compatibility and Risk"]
    D --> E["Update Dependencies"]
    E --> F["Run Tests and Security Checks"]
    F --> G{"Validation Successful?"}
    G -->|Yes| H["Review and Merge"]
    G -->|No| I["Investigate or Revert"]
    I --> D
    H --> J["Deploy and Monitor"]
```

### 🖆 Patch Updates

Patch updates generally contain backward-compatible bug fixes.

They are often lower risk than major updates, but should still be validated.

### 🖆 Minor Updates

Minor updates introduce backward-compatible functionality under SemVer.

Check release notes for behavior changes and new requirements.

### 🖆 Major Updates

Major updates may introduce breaking changes.

Before upgrading:

* Review migration guides.
* Identify removed APIs.
* Check runtime compatibility.
* Update application code.
* Test integrations.
* Validate deployment behavior.

# 🗁 Dependency Security

Dependencies can introduce security vulnerabilities into an application.

A vulnerable package may expose an application to:

* Remote code execution
* Cross-site scripting
* SQL injection
* Denial-of-service attacks
* Authentication bypass
* Information disclosure
* Supply-chain compromise

### 🖆 Dependency Vulnerability Scanning

For npm:

```bash
npm audit
```

To attempt automatic remediation:

```bash
npm audit fix
```

Automatic remediation can modify dependency versions and the lockfile. Review the changes and run tests before merging.

### 🖆 Dependency Security Workflow

```mermaid
flowchart TD
    A["Dependency Inventory"] --> B["Vulnerability Scan"]
    B --> C{"Vulnerability Found?"}
    C -->|No| D["Continue Monitoring"]
    C -->|Yes| E["Assess Severity and Exposure"]
    E --> F["Find Patched Version"]
    F --> G["Update Dependency"]
    G --> H["Run Tests"]
    H --> I["Deploy Fix"]
    I --> J["Verify Resolution"]
```

### 🖆 Software Composition Analysis

Software Composition Analysis (SCA) identifies and evaluates third-party components used by a project.

SCA tools can provide:

* Dependency inventories
* Vulnerability detection
* License information
* Dependency relationships
* Version analysis
* Policy enforcement

Common tools include:

* GitHub Dependabot
* Snyk
* OWASP Dependency-Check
* Socket
* Trivy

Tool capabilities and supported ecosystems vary.

### 🖆 Software Bill of Materials

A Software Bill of Materials (SBOM) is a structured inventory of software components included in an application or software product.

An SBOM can include:

* Package names
* Versions
* Suppliers
* Component identifiers
* Dependency relationships
* License information

Common SBOM formats include:

* SPDX
* CycloneDX

SBOMs help organizations understand which products may be affected when a vulnerability is discovered in a dependency.

# 🗁 Supply Chain Security

Software supply chain security protects the process through which software dependencies are obtained, built, distributed, and deployed.

A package can be dangerous even when its name appears familiar.

Risks include:

* Typosquatting
* Dependency confusion
* Compromised maintainer accounts
* Malicious package releases
* Compromised package registries
* Build-system compromise
* Unexpected dependency replacement

### 🖆 Typosquatting

Typosquatting occurs when an attacker publishes a package with a name similar to a legitimate package.

For example:

```text
legitimate-package
legitimate-pakage
```

A developer may accidentally install the malicious package due to a typing mistake.

### 🖆 Dependency Confusion

Dependency confusion occurs when package resolution selects an unintended package from another registry, potentially because of naming or registry-priority mistakes.

This can expose internal package names or introduce malicious code.

### 🖆 Supply Chain Protection

* Use trusted package registries.
* Verify package names before installation.
* Review maintainers and release history.
* Pin critical tooling versions.
* Protect package publishing credentials.
* Use automated vulnerability scanning.
* Review unexpected dependency changes.
* Generate and retain SBOMs where appropriate.
* Protect CI/CD credentials and build infrastructure.

# 🗁 Dependency License Management

Open-source dependencies are distributed under licenses that define how software can be used, modified, and redistributed.

Common licenses include:

| License | General Characteristics |
|---|---|
| MIT | Permissive license with notice requirements |
| Apache 2.0 | Permissive license with patent-related provisions |
| BSD | Permissive license family |
| GPL | Copyleft license with distribution obligations |
| LGPL | Copyleft license with conditions specific to covered libraries |
| MPL 2.0 | File-level copyleft characteristics |

License compatibility matters when distributing software, especially commercial products.

### 🖆 License Review Process

1. Generate a dependency inventory.
2. Identify direct and transitive dependency licenses.
3. Review license obligations.
4. Evaluate compatibility with the project.
5. Record required notices.
6. Establish a process for future dependency changes.

Do not assume that a package is unrestricted merely because its source code is publicly available.

# 🗁 Removing Unused Dependencies

Unused dependencies increase maintenance overhead and may introduce unnecessary security and licensing risks.

Common causes include:

* Features removed from the application
* Replaced libraries
* Abandoned experiments
* Dependencies left after refactoring
* Duplicate packages

### 🖆 Identify Unused Packages

Useful tools include:

* `depcheck`
* `knip`
* Package-manager dependency analysis commands

For example:

```bash
npx depcheck
```

Automated analysis can produce false positives, particularly with dynamically loaded modules, plugins, configuration files, and framework conventions.

Review results before removing packages.

### 🖆 Removal Workflow

```mermaid
flowchart TD
    A["Analyze Project Dependencies"] --> B["Identify Unused Packages"]
    B --> C["Check Dynamic Usage"]
    C --> D["Remove Candidate Dependency"]
    D --> E["Run Tests and Build"]
    E --> F{"Project Works?"}
    F -->|Yes| G["Commit Changes"]
    F -->|No| H["Restore or Fix Dependency Usage"]
    H --> E
```

# 🗁 Dependency Injection and Dependency Management

Dependency management and dependency injection are related but different concepts.

Dependency management handles external package requirements and versions.

Dependency injection is a design technique in which a component receives its required dependencies rather than constructing them internally.

### 🖆 Without Dependency Injection

```typescript
class UserService {
  private repository = new UserRepository();

  async getUser(id: string) {
    return this.repository.findById(id);
  }
}
```

The service creates its own repository, making substitution and testing more difficult.

### 🖆 With Dependency Injection

```typescript
interface UserRepository {
  findById(id: string): Promise<User | null>;
}

class UserService {
  constructor(
    private readonly repository: UserRepository
  ) {}

  async getUser(id: string) {
    return this.repository.findById(id);
  }
}
```

Now the repository implementation can be provided externally.

### 🖆 Benefits

* Easier unit testing
* Reduced coupling
* Flexible implementations
* Improved maintainability
* Clearer component boundaries

Dependency injection does not replace package management. It addresses how application components depend on one another at runtime.

# 🗁 Monorepo Dependency Management

A monorepo stores multiple projects or packages within a single repository.

Example:

```text
company-platform/
├── apps/
│   ├── web/
│   ├── api/
│   └── admin/
├── packages/
│   ├── shared-types/
│   ├── ui/
│   └── utilities/
├── package.json
└── pnpm-workspace.yaml
```

### 🖆 Workspace Configuration

Example `pnpm-workspace.yaml`:

```yaml
packages:
  - "apps/*"
  - "packages/*"
```

### 🖆 Workspace Benefits

* Shared dependency management
* Reusable internal packages
* Coordinated code changes
* Centralized tooling
* Consistent development workflows

### 🖆 Workspace Challenges

* Dependency version coordination
* Larger installation graphs
* Build ordering
* Shared configuration complexity
* More complicated release management

Use workspace tools and clear package boundaries to keep monorepos maintainable.

# 🗁 Dependency Management in CI/CD

Dependencies should be installed and validated consistently during automated builds.

A CI/CD pipeline can include:

* Dependency installation
* Lockfile validation
* Vulnerability scanning
* License checking
* Automated testing
* Build verification
* SBOM generation

### 🖆 CI/CD Dependency Workflow

```mermaid
flowchart TD
    A["Code Commit"] --> B["Checkout Repository"]
    B --> C["Install Locked Dependencies"]
    C --> D["Run Security Scan"]
    D --> E["Run Tests"]
    E --> F["Build Application"]
    F --> G["Generate SBOM"]
    G --> H["Package and Deploy"]
```

### 🖆 Example GitHub Actions Workflow

```yaml
name: Dependency Validation

on:
  push:
    branches:
      - main
  pull_request:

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
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Audit Dependencies
        run: npm audit --audit-level=high

      - name: Run Tests
        run: npm test

      - name: Build
        run: npm run build
```

In production, review and pin third-party GitHub Actions to trusted full commit SHAs, and choose a Node.js version supported by the application and its dependencies.

# 🗁 Automated Dependency Updates

Automated dependency update tools monitor package releases and create update proposals.

Examples include:

* Dependabot
* Renovate

These tools can help with:

* Version updates
* Security patches
* Grouped dependency updates
* Scheduled maintenance
* Pull request generation

### 🖆 Dependabot Configuration

Example `.github/dependabot.yml`:

```yaml
version: 2

updates:
  - package-ecosystem: npm
    directory: "/"
    schedule:
      interval: weekly
    open-pull-requests-limit: 10

  - package-ecosystem: github-actions
    directory: "/"
    schedule:
      interval: weekly
```

Automated updates should still pass compatibility checks, tests, security review, and code review before deployment.

# 🗁 Dependency Management Best Practices

### 🖆 Dependency Selection

* Prefer actively maintained packages.
* Review package documentation.
* Evaluate community adoption and maintenance history.
* Check license compatibility.
* Consider package size and runtime overhead.
* Avoid adding dependencies for trivial functionality.
* Prefer established packages when they reduce meaningful engineering risk.

### 🖆 Version Control

* Follow a consistent versioning strategy.
* Commit application lockfiles.
* Review dependency updates.
* Use reproducible installation commands.
* Keep runtime and tooling versions documented.

### 🖆 Security

* Scan dependencies regularly.
* Prioritize security updates based on severity and exposure.
* Verify package authenticity.
* Protect registry credentials.
* Review transitive dependencies.
* Generate SBOMs where required.

### 🖆 Maintenance

* Remove unused packages.
* Avoid unnecessary duplicate libraries.
* Review dependency health periodically.
* Upgrade unsupported packages.
* Test major updates in controlled environments.
* Document important compatibility constraints.

# 🗁 Common Dependency Management Mistakes

| Mistake | Consequence | Better Approach |
|---|---|---|
| Ignoring lockfiles | Inconsistent installations | Commit and use lockfiles |
| Installing unnecessary packages | Increased maintenance burden | Evaluate before adding |
| Using outdated libraries | Security and compatibility risks | Review and update regularly |
| Updating everything blindly | Unexpected breaking changes | Review changes and test |
| Ignoring transitive dependencies | Hidden vulnerabilities | Use dependency scanning |
| Installing untrusted packages | Supply-chain compromise | Verify package sources |
| Ignoring licenses | Legal and distribution problems | Perform license reviews |
| Keeping unused packages | Larger attack surface | Remove unnecessary dependencies |
| Sharing incompatible versions | Runtime conflicts | Coordinate package requirements |
| Ignoring peer dependencies | Integration failures | Check framework compatibility |

# 🗁 Practical Exercises

### 🖆 Exercise: Analyze a Node.js Project

Create a Node.js project and install:

* Express
* PostgreSQL driver
* TypeScript
* Vitest
* ESLint

Tasks:

* Classify each dependency.
* Inspect `package.json`.
* Generate a lockfile.
* Install dependencies using `npm ci`.
* Explain why the lockfile is important.

### 🖆 Exercise: Resolve a Version Conflict

Create a sample project with packages that require different versions of a shared dependency.

Tasks:

* Inspect the dependency tree.
* Identify the conflicting requirements.
* Review peer dependencies.
* Select compatible versions.
* Regenerate the lockfile.
* Run the tests.

### 🖆 Exercise: Perform a Dependency Security Audit

Run:

```bash
npm audit
```

Tasks:

* Identify vulnerable packages.
* Determine whether they are direct or transitive dependencies.
* Review vulnerability severity.
* Find available patched versions.
* Apply an appropriate update.
* Verify the fix.

### 🖆 Exercise: Generate an SBOM

Generate an SBOM using an appropriate tool that supports your project.

Tasks:

* Identify direct dependencies.
* Identify transitive dependencies.
* Record package versions.
* Review license metadata.
* Inspect dependency relationships.
* Save the generated SBOM as a build artifact.

### 🖆 Exercise: Automate Dependency Updates

Configure Dependabot or Renovate.

Tasks:

* Enable weekly updates.
* Configure the package ecosystem.
* Review an automatically generated update request.
* Run tests.
* Inspect the lockfile changes.
* Merge only after validation.

# 🗁 Knowledge Check

1. What is dependency management?
2. What is the difference between direct and transitive dependencies?
3. Why are development dependencies separated from runtime dependencies?
4. What are peer dependencies?
5. What is the purpose of a package manifest?
6. Why should applications commit lockfiles?
7. What is semantic versioning?
8. What is the difference between MAJOR, MINOR, and PATCH releases?
9. How do caret and tilde version ranges differ?
10. What is dependency resolution?
11. What causes dependency conflicts?
12. Why should dependencies be scanned for vulnerabilities?
13. What is Software Composition Analysis?
14. What is an SBOM?
15. What is dependency confusion?
16. Why is license compatibility important?
17. How can unused dependencies affect security?
18. What is the difference between dependency management and dependency injection?
19. How does a monorepo workspace manage internal packages?
20. How can CI/CD pipelines improve dependency reliability?

# 🗁 Key Takeaways

* Dependency management controls the lifecycle of external software components.
* Dependencies can be direct, transitive, runtime, development, peer, or optional.
* Package managers automate installation, resolution, updates, and removal.
* Semantic Versioning communicates compatibility expectations.
* Lockfiles improve installation consistency and reproducibility.
* Dependency updates require compatibility checks and testing.
* Security scanning helps identify vulnerabilities in direct and transitive dependencies.
* Supply chain security protects applications from malicious or compromised packages.
* License management helps maintain compliance with distribution requirements.
* Removing unused packages reduces unnecessary maintenance and exposure.
* Dependency injection improves application design but is distinct from package management.
* CI/CD automation makes dependency validation repeatable and reliable.
