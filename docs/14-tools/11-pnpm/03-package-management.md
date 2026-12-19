# pnpm Package Management

Package management is the process of installing, updating, removing, inspecting, and maintaining software dependencies within a project.

pnpm provides commands for managing production dependencies, development dependencies, optional dependencies, package versions, and package metadata.

This document covers practical pnpm package management operations, dependency installation strategies, package inspection, and maintenance workflows.

# 🗁 Understanding Package Management

A JavaScript project typically depends on external packages to provide reusable functionality.

For example:

* Express provides web application functionality.
* React provides user interface functionality.
* TypeScript provides static type checking.
* ESLint provides code quality analysis.
* Vitest provides testing functionality.

pnpm manages these packages and records their declared requirements in `package.json`.

# 🗁 Initializing a Project

Create a project directory:

```bash
mkdir pnpm-project
cd pnpm-project
```

Initialize a new project:

```bash
pnpm init
```

Create a package using default values:

```bash
pnpm init
```

Unlike npm's `npm init -y`, pnpm's initialization command may use an interactive workflow depending on the version. Review the prompts and generated metadata.

A typical project structure:

```text
pnpm-project/
├── package.json
└── pnpm-lock.yaml
```

The lockfile is generated when dependencies are installed.

# 🗁 Installing Dependencies

Install all dependencies declared in `package.json`:

```bash
pnpm install
```

Short form:

```bash
pnpm i
```

Install a specific package:

```bash
pnpm add express
```

Install a specific version:

```bash
pnpm add express@4.21.2
```

Install the latest version:

```bash
pnpm add express@latest
```

Install multiple packages:

```bash
pnpm add express cors dotenv
```

pnpm updates `package.json` and `pnpm-lock.yaml` as appropriate.

# 🗁 Installing Development Dependencies

Development dependencies are packages used during development, testing, linting, or building.

Install a development dependency:

```bash
pnpm add -D typescript
```

Short form:

```bash
pnpm add -D eslint
```

Install multiple development dependencies:

```bash
pnpm add -D typescript eslint prettier vitest
```

The `-D` option saves packages under `devDependencies`.

Example:

```json
{
  "devDependencies": {
    "eslint": "^9.0.0",
    "prettier": "^3.0.0",
    "typescript": "^5.0.0",
    "vitest": "^2.0.0"
  }
}
```

# 🗁 Installing Optional Dependencies

Optional dependencies are packages that may be used when available but are not essential for the application's basic operation.

Install an optional dependency:

```bash
pnpm add -O package-name
```

Example:

```bash
pnpm add -O fsevents
```

The `-O` option saves the package under `optionalDependencies`.

Example:

```json
{
  "optionalDependencies": {
    "fsevents": "^2.3.3"
  }
}
```

Optional dependencies may fail to install on unsupported platforms without necessarily causing the entire installation to fail.

# 🗁 Installing Peer Dependencies

Peer dependencies describe packages that a library expects its consuming project to provide.

Example library configuration:

```json
{
  "name": "my-react-library",
  "peerDependencies": {
    "react": "^18.0.0 || ^19.0.0"
  }
}
```

Install a package with peer dependencies:

```bash
pnpm add my-react-library
```

Modern pnpm versions automatically install peer dependencies by default when configured to do so.

Inspect the relevant setting:

```bash
pnpm config get auto-install-peers
```

A project can configure peer dependency behavior in `.npmrc`:

```ini
auto-install-peers=true
```

Peer dependency compatibility should still be checked carefully, especially when multiple versions of a framework are involved.

# 🗁 Installing Global Packages

Global packages are available outside an individual project.

Install a global package:

```bash
pnpm add --global typescript
```

Short form:

```bash
pnpm add -g typescript
```

Install a global development tool:

```bash
pnpm add -g eslint
```

List global packages:

```bash
pnpm list --global
```

Remove a global package:

```bash
pnpm remove --global eslint
```

For project-specific tools, prefer local development dependencies to ensure that everyone uses compatible versions.

# 🗁 Installing Packages from Git

pnpm can install packages directly from Git repositories.

Install from a Git repository:

```bash
pnpm add github:user/repository
```

Install a specific branch:

```bash
pnpm add github:user/repository#branch-name
```

Install a specific commit:

```bash
pnpm add github:user/repository#commit-hash
```

Git-based dependencies can be useful when testing unreleased changes or consuming packages that are not published to a registry.

For production projects, prefer stable releases or immutable commit references rather than relying on a branch that may change.

# 🗁 Installing Packages from Local Directories

Install a local package:

```bash
pnpm add ../my-library
```

Use a local directory through a workspace or link:

```bash
pnpm link ../my-library
```

For packages maintained together in a monorepo, workspace dependencies are generally preferable because they provide more structured dependency management.

# 🗁 Removing Dependencies

Remove a package:

```bash
pnpm remove express
```

Remove multiple packages:

```bash
pnpm remove express cors
```

Remove a development dependency:

```bash
pnpm remove -D typescript
```

Remove an optional dependency:

```bash
pnpm remove -O package-name
```

Remove a global package:

```bash
pnpm remove --global eslint
```

Removing a package updates the project's package metadata and lockfile.

# 🗁 Updating Dependencies

Update dependencies within their declared version ranges:

```bash
pnpm update
```

Update a specific package:

```bash
pnpm update express
```

Update a development dependency:

```bash
pnpm update -D typescript
```

Update dependencies to their latest available versions, including versions outside their declared ranges:

```bash
pnpm update --latest
```

Update one package to its latest version:

```bash
pnpm update express --latest
```

The `--latest` option can introduce breaking changes. Review package release notes and run tests before adopting major updates.

# 🗁 Checking Outdated Packages

Display packages with newer available versions:

```bash
pnpm outdated
```

Check a specific package:

```bash
pnpm outdated express
```

Inspect package metadata:

```bash
pnpm view express
```

Check the latest published version:

```bash
pnpm view express version
```

Inspect available versions:

```bash
pnpm view express versions
```

These commands help identify upgrade opportunities before modifying dependencies.

# 🗁 Installing Exact Package Versions

Install a specific package version:

```bash
pnpm add express@4.21.2
```

Configure exact version saving:

```bash
pnpm config set save-exact true
```

With this configuration, newly added dependencies are saved without a version range.

Example:

```json
{
  "dependencies": {
    "express": "4.21.2"
  }
}
```

Disable exact version saving:

```bash
pnpm config set save-exact false
```

Exact version declarations control the version range in `package.json`, while the lockfile records the resolved dependency graph.

# 🗁 Installing Without Saving

Install a package without modifying the project's dependency declarations:

```bash
pnpm add --no-save package-name
```

This can be useful for temporary experimentation.

For repeatable project tooling, declare required packages in `package.json` instead of depending on temporary installations.

# 🗁 Reinstalling Dependencies

Install dependencies from the project's package metadata and lockfile:

```bash
pnpm install
```

For CI environments, use:

```bash
pnpm install --frozen-lockfile
```

This prevents pnpm from updating the lockfile during installation and fails if the lockfile is inconsistent with the project manifests.

Unlike `npm ci`, `pnpm install` does not generally require deleting the existing `node_modules` directory before installation.

# 🗁 Dependency Inspection

List installed packages:

```bash
pnpm list
```

List direct dependencies:

```bash
pnpm list --depth 0
```

List production dependencies:

```bash
pnpm list --prod
```

List development dependencies:

```bash
pnpm list --dev
```

Inspect a particular package:

```bash
pnpm why express
```

Inspect dependency information:

```bash
pnpm view express
```

These commands help understand which packages are installed and how they are used.

# 🗁 Running Package Binaries

Execute a locally installed package binary:

```bash
pnpm exec eslint .
```

Execute a package using pnpm's `dlx` command:

```bash
pnpm dlx cowsay "Hello pnpm"
```

`pnpm dlx` downloads a package temporarily and executes its binary without adding it to the project's dependencies.

For repeatable project workflows, install the tool as a development dependency and use a package script.

# 🗁 Managing Package Metadata

Display project metadata:

```bash
pnpm pkg get name
pnpm pkg get version
pnpm pkg get dependencies
```

Set a package property:

```bash
pnpm pkg set description="A pnpm-managed application"
```

Set a script:

```bash
pnpm pkg set scripts.dev="node --watch src/index.js"
```

Delete a property:

```bash
pnpm pkg delete description
```

These commands modify `package.json` without requiring manual editing.

# 🗁 Dependency Installation Options

| Option | Purpose |
|---|---|
| `-D` | Add to `devDependencies` |
| `-O` | Add to `optionalDependencies` |
| `-g` | Install globally |
| `--save-exact` | Save an exact package version |
| `--no-save` | Avoid saving the dependency declaration |
| `--frozen-lockfile` | Prevent lockfile updates |
| `--prod` | Install production dependencies only in supported install workflows |
| `--offline` | Use available local package data without network access |
| `--ignore-scripts` | Skip package lifecycle scripts |

Check command-specific help because available options and behavior can vary between pnpm versions.

# 🗁 Understanding the Package Management Lifecycle

```mermaid
flowchart TD
    A["Initialize Project"] --> B["Add Dependencies"]
    B --> C["Update package.json"]
    C --> D["Resolve Dependency Graph"]
    D --> E["Update pnpm-lock.yaml"]
    E --> F["Install Package Content"]
    F --> G["Create node_modules Links"]
    G --> H["Develop Application"]
    H --> I["Inspect and Update Dependencies"]
    I --> B
```

# 🗁 Practical Example: Express Application

Create a project:

```bash
mkdir express-pnpm-app
cd express-pnpm-app
pnpm init
```

Install Express:

```bash
pnpm add express
```

Install development tools:

```bash
pnpm add -D nodemon
```

Create the source directory:

```bash
mkdir src
```

Create `src/index.js`:

```javascript
const express = require("express");

const app = express();
const PORT = process.env.PORT || 3000;

app.get("/", (req, res) => {
  res.json({
    message: "Express application using pnpm"
  });
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

Add scripts:

```bash
pnpm pkg set scripts.start="node src/index.js"
pnpm pkg set scripts.dev="nodemon src/index.js"
```

Start the development server:

```bash
pnpm run dev
```

Start the application normally:

```bash
pnpm start
```

# 🗁 Practical Example: Dependency Maintenance

Check outdated packages:

```bash
pnpm outdated
```

Inspect a dependency:

```bash
pnpm why express
```

Update compatible dependencies:

```bash
pnpm update
```

Review the dependency tree:

```bash
pnpm list --depth 0
```

Run tests:

```bash
pnpm test
```

Review the changes to:

* `package.json`
* `pnpm-lock.yaml`

Commit the changes after validating the application.

# 🗁 Common Mistakes

**Installing development dependencies as production dependencies**

Use `pnpm add -D` for build tools, test frameworks, and development-only utilities.

**Using `pnpm update --latest` without reviewing changes**

This can introduce major version upgrades and breaking changes. Review compatibility and test the application.

**Ignoring the lockfile**

Committing `pnpm-lock.yaml` is important for consistent installations across environments.

**Importing undeclared dependencies**

Declare packages directly when application code imports them. Do not rely on another package's internal dependencies.

**Installing every tool globally**

Global installations can create inconsistent versions across machines. Prefer project-local tools for team projects.

**Editing the lockfile manually**

Let pnpm generate and maintain the lockfile through its package management commands.

**Using temporary execution for permanent tools**

`pnpm dlx` is useful for one-time commands, but frequently used project tools should generally be declared in `devDependencies`.

# 🗁 Best Practices

* Declare runtime packages in `dependencies`.
* Declare development tools in `devDependencies`.
* Use `optionalDependencies` only for genuinely optional packages.
* Use peer dependencies when developing reusable libraries that expect consumers to provide a framework or runtime package.
* Commit `pnpm-lock.yaml`.
* Use `pnpm install --frozen-lockfile` in CI/CD.
* Review dependency updates before merging.
* Prefer exact versions when project requirements demand strict version declarations.
* Avoid unnecessary global installations.
* Use `pnpm why` to investigate dependency relationships.
* Run tests and builds after changing dependencies.

# 🗁 Practice Exercises

1. Initialize a new pnpm project.
2. Install Express and dotenv.
3. Install TypeScript and ESLint as development dependencies.
4. Add an optional dependency.
5. Install a specific version of a package.
6. Remove a dependency.
7. Check outdated packages.
8. Update one package within its declared version range.
9. Inspect the dependency tree using `pnpm list`.
10. Investigate a package using `pnpm why`.
11. Create a development script using `pnpm pkg set`.
12. Install dependencies using `pnpm install --frozen-lockfile`.

# 🗁 Quick Reference

| Task | Command |
|---|---|
| Initialize project | `pnpm init` |
| Install dependencies | `pnpm install` |
| Add dependency | `pnpm add express` |
| Add development dependency | `pnpm add -D typescript` |
| Add optional dependency | `pnpm add -O package-name` |
| Install global package | `pnpm add -g typescript` |
| Remove dependency | `pnpm remove express` |
| Update dependencies | `pnpm update` |
| Update to latest versions | `pnpm update --latest` |
| Check outdated packages | `pnpm outdated` |
| List dependencies | `pnpm list` |
| Inspect dependency origin | `pnpm why express` |
| Execute local binary | `pnpm exec eslint .` |
| Execute temporary package | `pnpm dlx cowsay "Hello"` |
| Read metadata | `pnpm pkg get name` |
| Set metadata | `pnpm pkg set description="Example"` |
| Frozen installation | `pnpm install --frozen-lockfile` |

# 🗁 Conclusion

pnpm provides a comprehensive package management workflow for JavaScript projects. Its commands cover dependency installation, package removal, version updates, metadata management, and dependency inspection.

Using the correct dependency categories and maintaining the lockfile helps create predictable and maintainable applications.
