# NPM Dependencies

Dependencies are external packages that a Node.js project requires to provide functionality, execute code, build applications, or perform development tasks.

NPM manages dependencies by downloading packages, resolving compatible versions, maintaining dependency trees, and recording installation details in `package.json` and `package-lock.json`.

Understanding dependency management is essential for building reliable, maintainable, and reproducible applications.

# 🗁 What Are Dependencies?

A dependency is a package that another package or project relies on.

For example, a REST API application might require:

* Express for HTTP routing.
* Mongoose for MongoDB integration.
* Dotenv for environment configuration.
* Jest or Vitest for testing.
* ESLint for code quality.

Example project:

```text
my-api/
├── node_modules/
├── src/
│   └── index.js
├── package.json
└── package-lock.json
```

The application declares its dependencies in `package.json`.

```json
{
  "name": "my-api",
  "version": "1.0.0",
  "dependencies": {
    "express": "^5.0.0",
    "mongoose": "^8.0.0",
    "dotenv": "^16.0.0"
  }
}
```

NPM reads these declarations and installs the required packages.

# 🗁 Types of Dependencies

NPM supports several dependency categories. Each category serves a different purpose.

The main categories are:

* `dependencies`
* `devDependencies`
* `peerDependencies`
* `peerDependenciesMeta`
* `optionalDependencies`
* `bundledDependencies`

# 🗁 dependencies

The `dependencies` field contains packages required by an application during normal execution.

These packages are generally needed in production.

Example:

```json
{
  "dependencies": {
    "express": "^5.0.0",
    "mongoose": "^8.0.0",
    "dotenv": "^16.0.0"
  }
}
```

Install a runtime dependency:

```bash
npm install express
```

Install multiple runtime dependencies:

```bash
npm install express mongoose dotenv
```

NPM adds the packages to the `dependencies` section.

Typical runtime dependencies include:

| Package | Purpose |
|---|---|
| `express` | HTTP server framework |
| `mongoose` | MongoDB object modeling |
| `dotenv` | Environment variable loading |
| `axios` | HTTP client |
| `jsonwebtoken` | JSON Web Token utilities |
| `bcrypt` | Password hashing |

Use `dependencies` when the application needs a package to perform its normal runtime operations.

# 🗁 devDependencies

The `devDependencies` field contains packages required during development, testing, linting, formatting, or building.

These packages are usually unnecessary for running the already-built application in production.

Example:

```json
{
  "devDependencies": {
    "typescript": "^5.0.0",
    "eslint": "^9.0.0",
    "prettier": "^3.0.0",
    "vitest": "^3.0.0"
  }
}
```

Install a development dependency:

```bash
npm install --save-dev eslint
```

Short form:

```bash
npm install -D eslint
```

Install multiple development dependencies:

```bash
npm install -D eslint prettier vitest typescript
```

Typical development dependencies include:

| Package | Purpose |
|---|---|
| `typescript` | TypeScript compiler |
| `eslint` | JavaScript and TypeScript linting |
| `prettier` | Code formatting |
| `vitest` | Testing framework |
| `nodemon` | Development server restarting |
| `vite` | Development server and build tooling |

# 🗁 Installing Without Saving

You can install a package without adding it to `package.json`.

```bash
npm install package-name --no-save
```

This is useful for temporary testing or troubleshooting.

However, the package is not declared as a project dependency, so another installation may not restore it.

# 🗁 Production and Development Installation

NPM supports installation modes that control whether development dependencies are installed.

Install all dependencies:

```bash
npm install
```

Install production dependencies only:

```bash
npm install --omit=dev
```

The older option is:

```bash
npm install --production
```

For a clean production-oriented installation using the lockfile:

```bash
npm ci --omit=dev
```

The `--omit=dev` option skips installing development dependencies into `node_modules`, but they remain represented in the lockfile.

# 🗁 peerDependencies

`peerDependencies` declares compatibility requirements for packages that are expected to be provided by the consuming project or its surrounding ecosystem.

This is especially important when building:

* React component libraries.
* Framework plugins.
* Express middleware.
* Build tool plugins.
* Extensions for other libraries.

Example:

```json
{
  "name": "my-react-components",
  "version": "1.0.0",
  "peerDependencies": {
    "react": "^18.0.0 || ^19.0.0",
    "react-dom": "^18.0.0 || ^19.0.0"
  }
}
```

The library expects its consumer to provide compatible React packages.

A consumer might install:

```bash
npm install my-react-components react react-dom
```

Peer dependencies help avoid incompatible or unnecessarily duplicated framework instances.

# 🗁 Understanding Peer Dependency Resolution

Consider this structure:

```text
my-application/
├── node_modules/
│   ├── react/
│   └── my-react-components/
└── package.json
```

The component library declares React as a peer dependency.

The consuming application supplies React, allowing the library to integrate with the application's React environment.

Modern NPM versions generally attempt to install compatible peer dependencies automatically when possible. Incompatible requirements can cause dependency resolution errors.

# 🗁 peerDependenciesMeta

`peerDependenciesMeta` adds metadata to peer dependencies.

A common use case is making a peer dependency optional.

Example:

```json
{
  "peerDependencies": {
    "typescript": "^5.0.0"
  },
  "peerDependenciesMeta": {
    "typescript": {
      "optional": true
    }
  }
}
```

This tells NPM that TypeScript is an optional peer dependency.

The package can support TypeScript integration without requiring every consumer to install TypeScript.

# 🗁 optionalDependencies

`optionalDependencies` contains packages that may improve functionality but are not essential for the main application to operate.

Example:

```json
{
  "optionalDependencies": {
    "fsevents": "^2.3.0"
  }
}
```

An installation failure involving an optional dependency does not necessarily cause the entire installation to fail.

A common use case is platform-specific functionality.

Your application must handle the possibility that an optional package is unavailable.

Example:

```javascript
let optionalFeature;

try {
  optionalFeature = await import("optional-feature");
} catch {
  console.log("Optional feature is unavailable");
}
```

Use optional dependencies only when the application can operate without them.

# 🗁 bundledDependencies

`bundledDependencies` specifies dependencies that should be included inside the published package archive.

The alternative spelling `bundleDependencies` is also supported.

Example:

```json
{
  "name": "my-package",
  "version": "1.0.0",
  "dependencies": {
    "some-library": "^2.0.0"
  },
  "bundledDependencies": [
    "some-library"
  ]
}
```

When the package is packed for publication, the selected dependency is included in the package archive.

This can be useful when distributing packages that need to carry selected dependency contents with them.

# 🗁 Comparing Dependency Types

| Dependency type | Primary purpose |
|---|---|
| `dependencies` | Runtime requirements |
| `devDependencies` | Development and build tools |
| `peerDependencies` | Compatibility with host packages |
| `peerDependenciesMeta` | Additional peer dependency metadata |
| `optionalDependencies` | Nonessential functionality |
| `bundledDependencies` | Dependencies included in the published archive |

# 🗁 Installing Dependencies

NPM provides several commands for managing dependencies.

### 🖆 Install a Runtime Dependency

```bash
npm install express
```

### 🖆 Install a Development Dependency

```bash
npm install --save-dev eslint
```

### 🖆 Install a Specific Version

```bash
npm install express@5.1.0
```

### 🖆 Install the Latest Version

```bash
npm install express@latest
```

### 🖆 Install a Prerelease Version

```bash
npm install express@next
```

### 🖆 Install Multiple Dependencies

```bash
npm install express mongoose dotenv
```

### 🖆 Install Multiple Development Dependencies

```bash
npm install -D eslint prettier vitest
```

### 🖆 Install All Declared Dependencies

```bash
npm install
```

NPM reads the project's manifest and installs the required dependencies.

# 🗁 Dependency Version Management

Dependency versions determine which releases NPM is allowed to install.

NPM uses Semantic Versioning ranges to describe acceptable versions.

A version follows this structure:

```text
MAJOR.MINOR.PATCH
```

For example:

```text
5.2.3
```

| Component | Description |
|---|---|
| MAJOR | Breaking changes |
| MINOR | Backward-compatible features |
| PATCH | Backward-compatible bug fixes |

# 🗁 Exact Version

An exact version specifies one particular release.

```json
{
  "dependencies": {
    "express": "5.1.0"
  }
}
```

Install an exact version declaration:

```bash
npm install --save-exact express@5.1.0
```

This is useful when strict version control is required.

# 🗁 Caret Range (^)

A caret range permits compatible updates that do not change the major version.

```json
{
  "dependencies": {
    "express": "^5.1.0"
  }
}
```

The range generally permits:

```text
>=5.1.0 <6.0.0
```

For versions beginning with zero, the caret has additional compatibility rules.

For example:

```text
^0.2.3
```

allows compatible releases from `0.2.3` up to, but not including, `0.3.0`.

# 🗁 Tilde Range (~)

A tilde range generally permits patch updates within the same minor version.

```json
{
  "dependencies": {
    "express": "~5.1.0"
  }
}
```

This corresponds to:

```text
>=5.1.0 <5.2.0
```

# 🗁 Greater Than and Less Than

You can specify explicit version boundaries.

```json
{
  "dependencies": {
    "some-package": ">=2.0.0 <4.0.0"
  }
}
```

This allows compatible releases within the specified range.

# 🗁 Wildcard Versions

A wildcard can match a broad range of releases.

```json
{
  "dependencies": {
    "some-package": "*"
  }
}
```

Using wildcards for important production dependencies is generally discouraged because the resolved version can change substantially over time.

# 🗁 Version Range Comparison

| Range | Meaning |
|---|---|
| `5.1.0` | Exact release |
| `^5.1.0` | Compatible updates below `6.0.0` |
| `~5.1.0` | Patch updates below `5.2.0` |
| `>=5.1.0` | Version `5.1.0` or higher |
| `5.x` | Releases in major version 5 |
| `*` | Any version |

# 🗁 Updating Dependencies

Dependencies need regular maintenance to receive bug fixes, security patches, and new features.

Check outdated dependencies:

```bash
npm outdated
```

Example output:

```text
Package   Current   Wanted   Latest
express   5.0.0     5.1.0    5.1.0
dotenv    16.0.0    16.4.7   17.0.0
```

The columns mean:

| Column | Meaning |
|---|---|
| Current | Installed version |
| Wanted | Highest version satisfying the declared range |
| Latest | Version associated with the latest dist-tag |

Update dependencies within their existing version ranges:

```bash
npm update
```

Update one dependency:

```bash
npm update express
```

Install a newer version and update its manifest declaration:

```bash
npm install express@latest
```

Update to a specific version:

```bash
npm install express@5.1.0
```

Inspect the installed version:

```bash
npm list express
```

# 🗁 Updating All Dependencies to Newer Major Versions

`npm update` normally respects the version ranges already declared in `package.json`.

It does not automatically rewrite every dependency declaration to the newest major version.

For example, if the manifest contains:

```json
{
  "dependencies": {
    "express": "^4.0.0"
  }
}
```

A normal update does not move the dependency to Express 5.

To upgrade the declared version:

```bash
npm install express@latest
```

For reviewing many dependencies together, tools such as `npm-check-updates` can help.

Install it temporarily:

```bash
npx npm-check-updates
```

Review available updates:

```bash
npx npm-check-updates
```

Update the manifest declarations:

```bash
npx npm-check-updates -u
```

Then install the new versions:

```bash
npm install
```

Review breaking changes and test the application after upgrading.

# 🗁 Removing Dependencies

Remove a runtime dependency:

```bash
npm uninstall express
```

Remove a development dependency:

```bash
npm uninstall eslint
```

Remove an optional dependency:

```bash
npm uninstall some-package
```

NPM updates the dependency declaration and lockfile.

Inspect the remaining direct dependencies:

```bash
npm list --depth=0
```

# 🗁 Dependency Tree

A dependency tree describes the relationships between installed packages.

Example:

```text
my-application
├── express
│   ├── body-parser
│   ├── cookie
│   └── send
├── mongoose
│   └── mongodb
└── dotenv
```

In this example:

* Express is a direct dependency.
* Body-parser, cookie, and send are transitive dependencies of Express.
* Mongoose is a direct dependency.
* MongoDB is a transitive dependency of Mongoose.
* Dotenv is a direct dependency.

The actual dependency tree depends on package versions and NPM's resolution and deduplication behavior.

# 🗁 Inspecting Dependency Trees

List direct dependencies:

```bash
npm list --depth=0
```

List the complete tree:

```bash
npm list
```

Inspect a particular package:

```bash
npm list express
```

Display the tree in JSON:

```bash
npm list --json
```

Display the dependency tree in a compact format:

```bash
npm ls --all
```

# 🗁 Understanding npm explain

The `npm explain` command identifies why a package exists in the dependency tree.

Example:

```bash
npm explain body-parser
```

It can show which direct or transitive dependency requires that package.

This is useful when investigating:

* Duplicate dependencies.
* Vulnerable transitive packages.
* Unexpected package installations.
* Dependency conflicts.
* Large dependency trees.

# 🗁 Dependency Deduplication

Dependency deduplication reduces unnecessary duplicate package installations.

Consider this example:

```text
my-app/
├── package-a/
│   └── node_modules/
│       └── shared-library@1.0.0
└── package-b/
    └── node_modules/
        └── shared-library@1.0.0
```

If both packages can use the same compatible version, NPM may place a shared copy higher in the dependency tree.

After deduplication:

```text
my-app/
├── node_modules/
│   └── shared-library@1.0.0
├── package-a/
└── package-b/
```

Run:

```bash
npm dedupe
```

This attempts to simplify the dependency tree without changing the declared version ranges in `package.json`.

Inspect the result:

```bash
npm ls shared-library
```

Deduplication cannot merge versions that must remain separate because of incompatible requirements.

# 🗁 Understanding package-lock.json

`package-lock.json` records the exact dependency resolution for a project.

It includes information such as:

* Resolved package versions.
* Package locations.
* Dependency relationships.
* Integrity hashes.
* Registry or source information.
* Dependency metadata.

Example:

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "lockfileVersion": 3,
  "packages": {
    "": {
      "name": "my-project",
      "version": "1.0.0",
      "dependencies": {
        "express": "^5.0.0"
      }
    },
    "node_modules/express": {
      "version": "5.1.0",
      "resolved": "https://registry.npmjs.org/express/-/express-5.1.0.tgz",
      "integrity": "sha512-example"
    }
  }
}
```

The example is abbreviated for illustration.

The `integrity` value is a package content verification hash, not an authentication credential.

# 🗁 Why package-lock.json Matters

Without a lockfile, different installations can resolve different compatible dependency releases.

For example:

```text
package.json:
express: ^5.0.0
```

One installation may resolve a particular compatible release, while a later installation may resolve a newer compatible release.

The lockfile records the resolved version so that subsequent installations can reproduce the same dependency tree.

For normal application projects, commit both files:

```text
package.json
package-lock.json
```

# 🗁 npm install vs npm ci

These commands have different purposes.

| Feature | `npm install` | `npm ci` |
|---|---|---|
| Uses package manifest | Yes | Yes |
| Uses lockfile | Yes | Yes |
| Updates lockfile when needed | Yes | No |
| Removes existing `node_modules` | No | Yes |
| Requires a lockfile | No | Yes |
| Suitable for dependency changes | Yes | No |
| Suitable for clean CI installation | Yes | Yes, preferred |

Use `npm install` when adding, removing, or updating dependencies.

Use `npm ci` when installing the already-defined dependency tree.

```bash
npm ci
```

If the manifest and lockfile are inconsistent, `npm ci` fails rather than modifying the lockfile.

# 🗁 Handling Peer Dependency Conflicts

Peer dependency conflicts occur when packages require incompatible versions of the same host dependency.

Example:

```text
Package A requires React ^18
Package B requires React ^19
Application installs React 19
```

NPM may report:

```text
npm error ERESOLVE unable to resolve dependency tree
```

Inspect peer dependency requirements:

```bash
npm view package-a peerDependencies
npm view package-b peerDependencies
```

Possible solutions:

* Upgrade or downgrade the conflicting packages.
* Select compatible package versions.
* Replace an incompatible package.
* Check whether an updated release supports the required peer version.

A temporary workaround is:

```bash
npm install --legacy-peer-deps
```

This tells NPM to ignore peer dependency conflicts during dependency resolution.

Use it cautiously because it can install combinations that package maintainers do not support.

# 🗁 Dependency Overrides

NPM provides `overrides` to replace dependency versions within the dependency tree.

Example:

```json
{
  "overrides": {
    "some-library": "^2.5.0"
  }
}
```

Override a dependency only when used by a specific parent package:

```json
{
  "overrides": {
    "parent-package": {
      "some-library": "^2.5.0"
    }
  }
}
```

Use cases include:

* Fixing a vulnerable transitive dependency.
* Applying a compatible patch.
* Resolving an outdated nested dependency.
* Testing a dependency upgrade before the parent package updates its requirements.

After modifying overrides:

```bash
npm install
```

Inspect the resulting dependency tree:

```bash
npm ls some-library
```

Overrides belong in the root project's `package.json`.

# 🗁 Dependency Security Auditing

Dependencies can introduce security vulnerabilities into an application.

NPM provides built-in security auditing.

Run:

```bash
npm audit
```

This checks the dependency tree against known vulnerability information available to the configured registry.

Attempt automatic fixes:

```bash
npm audit fix
```

Inspect vulnerabilities in JSON format:

```bash
npm audit --json
```

Run an audit without changing installed packages:

```bash
npm audit --dry-run
```

# 🗁 Understanding npm audit Output

NPM classifies vulnerabilities by severity.

| Severity | Meaning |
|---|---|
| Low | Limited impact |
| Moderate | Moderate security impact |
| High | Significant security impact |
| Critical | Severe security impact |

A vulnerability report can contain:

* Affected package.
* Vulnerable version range.
* Patched version.
* Dependency path.
* Advisory information.
* Suggested remediation.

A vulnerable transitive dependency may require updating or replacing its parent package.

# 🗁 Production Dependency Auditing

To focus on production dependencies:

```bash
npm audit --omit=dev
```

This is useful when checking vulnerabilities that affect the production installation.

An audit result should be evaluated in the context of the application's actual usage and deployment environment.

# 🗁 Dependency Management Workflow

The following workflow illustrates a practical dependency management process.

```mermaid
flowchart TD
    A["Identify package requirement"] --> B["Inspect package metadata"]
    B --> C["Check version compatibility"]
    C --> D["Choose dependency category"]
    D --> E["Install package"]
    E --> F["Update package.json"]
    F --> G["Update package-lock.json"]
    G --> H["Test application"]
    H --> I["Run dependency audit"]
    I --> J["Review and resolve issues"]
    J --> K["Commit manifest and lockfile"]
```

# 🗁 Practical Example: Managing Dependencies in a Node.js API

Create a project:

```bash
mkdir dependency-demo
cd dependency-demo
npm init -y
```

Configure ESM:

```bash
npm pkg set type="module"
```

Install runtime dependencies:

```bash
npm install express dotenv
```

Install development dependencies:

```bash
npm install -D eslint nodemon
```

Inspect the manifest:

```bash
npm pkg get dependencies
npm pkg get devDependencies
```

Inspect the dependency tree:

```bash
npm list --depth=0
```

Check for outdated dependencies:

```bash
npm outdated
```

Run a security audit:

```bash
npm audit
```

Remove an unused package:

```bash
npm uninstall nodemon
```

Perform a clean installation:

```bash
npm ci
```

This workflow demonstrates how NPM manages dependency declarations, installations, updates, auditing, and clean builds.

# 🗁 Troubleshooting

### 🖆 ERESOLVE Dependency Conflict

**Problem:**

```text
npm error ERESOLVE unable to resolve dependency tree
```

**Cause:**

Two or more packages have incompatible dependency or peer dependency requirements.

**Solution:**

Inspect the requirements:

```bash
npm view package-name peerDependencies
npm explain package-name
```

Install compatible versions and retry.

### 🖆 Missing Dependency

**Problem:**

```text
Error [ERR_MODULE_NOT_FOUND]
```

**Cause:**

The package may not be installed or may not be accessible through the requested import path.

**Solution:**

Check installation:

```bash
npm list package-name
```

Install the missing package:

```bash
npm install package-name
```

### 🖆 Package Version Mismatch

**Problem:**

The installed version differs from the expected version.

**Cause:**

The manifest permits a version range that includes multiple releases.

**Solution:**

Inspect the declared range:

```bash
npm pkg get dependencies
```

Inspect the installed version:

```bash
npm list package-name
```

Use an exact version declaration if strict pinning is necessary:

```bash
npm install --save-exact package-name@1.2.3
```

### 🖆 npm ci Fails

**Problem:**

```text
npm ci
```

fails because the lockfile does not match `package.json`.

**Cause:**

The dependency manifest changed without updating the lockfile.

**Solution:**

Regenerate or synchronize the lockfile:

```bash
npm install
```

Then retry:

```bash
npm ci
```

### 🖆 Duplicate Dependencies

**Problem:**

Multiple versions of the same package appear in the dependency tree.

**Cause:**

Different dependencies require incompatible version ranges.

**Solution:**

Inspect the tree:

```bash
npm ls package-name
```

Try deduplication:

```bash
npm dedupe
```

If incompatible requirements remain, multiple versions may be necessary.

### 🖆 Vulnerable Dependency

**Problem:**

NPM reports a vulnerable package.

**Solution:**

Inspect the report:

```bash
npm audit
```

Attempt compatible fixes:

```bash
npm audit fix
```

Review any remaining issues and upgrade affected packages deliberately.

# 🗁 Best Practices

* Keep runtime packages in `dependencies`.
* Keep build, test, lint, and formatting tools in `devDependencies`.
* Use `peerDependencies` for plugin and library compatibility requirements.
* Mark genuinely optional integrations as optional.
* Prefer maintained packages with clear documentation.
* Avoid unnecessary dependencies.
* Review dependency versions before upgrading.
* Commit `package-lock.json` for application projects.
* Use `npm ci` in CI/CD pipelines.
* Run `npm audit` regularly.
* Investigate transitive dependencies when vulnerabilities appear.
* Use `overrides` carefully and document why they are needed.
* Test the application after dependency changes.
* Avoid using `--force` or `--legacy-peer-deps` as routine solutions.
* Keep production installations free of unnecessary development packages.

# 🗁 Practice Exercises

**Exercise 1: Dependency Categories**

Create a project and install:

* Express as a runtime dependency.
* ESLint as a development dependency.
* React as a peer dependency in a sample library manifest.

Inspect the resulting `package.json`.

**Exercise 2: Version Ranges**

Create dependency declarations using:

* An exact version.
* A caret range.
* A tilde range.
* A wildcard.

Explain which versions each declaration allows.

**Exercise 3: Dependency Inspection**

Run:

```bash
npm list --depth=0
npm list
npm outdated
npm explain express
```

Identify direct and transitive dependencies.

**Exercise 4: Dependency Updates**

Install an older compatible package version, check for updates, and upgrade it.

Compare the changes in:

* `package.json`
* `package-lock.json`

**Exercise 5: Peer Dependency Conflicts**

Create or inspect a package with peer dependency requirements.

Identify the conflict and select compatible package versions.

**Exercise 6: Dependency Deduplication**

Inspect a dependency tree containing multiple versions of the same package.

Run:

```bash
npm dedupe
```

Compare the dependency tree before and after.

**Exercise 7: Security Audit**

Run:

```bash
npm audit
npm audit --omit=dev
```

Compare the production and complete dependency audit results.

**Exercise 8: Reproducible Installation**

Delete `node_modules` and execute:

```bash
npm ci
```

Verify that the installed dependency tree matches the lockfile.

# 🗁 Summary

NPM dependency management controls the external packages required by a Node.js project.

You should now understand:

* Runtime and development dependencies.
* Peer and optional dependencies.
* Bundled dependencies.
* Semantic Versioning and version ranges.
* Dependency installation and removal.
* Dependency trees and deduplication.
* Lockfile management.
* Reproducible installation with `npm ci`.
* Dependency overrides.
* Security auditing and vulnerability remediation.

These practices help maintain consistent installations, reduce dependency conflicts, and improve application reliability.
