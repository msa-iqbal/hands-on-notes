# pnpm Fundamentals

pnpm is a performant package manager for JavaScript and Node.js applications. It manages project dependencies, executes scripts, resolves package versions, and supports monorepos through workspace functionality.

Its architecture is designed to reduce duplicated package storage while maintaining reliable dependency isolation.

Understanding pnpm fundamentals helps developers manage dependencies efficiently and build predictable development workflows.

# 🗁 What Is a Package Manager?

A package manager is a tool that automates the installation, updating, removal, and management of software packages.

In JavaScript development, packages provide reusable functionality such as:

* Web frameworks.
* Database drivers.
* Authentication libraries.
* Utility functions.
* Development tools.
* Testing frameworks.
* Build tools.

A package manager downloads packages, resolves their dependencies, and makes them available to an application.

Common JavaScript package managers include:

* npm
* pnpm
* Yarn
* Bun

# 🗁 What Makes pnpm Different?

pnpm uses a content-addressable filesystem store to avoid storing multiple independent copies of identical package content.

Instead of copying every dependency into every project's `node_modules`, pnpm stores package content centrally and links it into individual projects.

Its major characteristics include:

* Shared package storage.
* Efficient dependency installation.
* Strict dependency resolution.
* Lockfile-based dependency management.
* Workspace support.
* Compatibility with the npm registry.
* Support for package scripts and publishing.

# 🗁 pnpm Architecture

pnpm's architecture consists of several important components.

**Content-addressable store**

A central storage location that holds package files. Package content is identified by its content and can be reused across projects.

**Virtual store**

The project's `node_modules/.pnpm` directory organizes installed package instances and their dependency relationships.

**Symbolic links and hard links**

pnpm uses filesystem links to make package content available in a project. The precise linking strategy depends on filesystem support and configuration.

**Dependency graph**

pnpm tracks relationships between packages so that dependencies can be resolved and installed consistently.

```mermaid
flowchart TD
    A["JavaScript Project"] --> B["pnpm CLI"]
    B --> C["Dependency Resolver"]
    C --> D["pnpm Lockfile"]
    C --> E["Content-Addressable Store"]
    E --> F["Virtual Store"]
    F --> G["node_modules Links"]
    G --> H["Application"]
```

# 🗁 Content-Addressable Store

The content-addressable store is one of pnpm's most important features.

Instead of storing a separate full copy of the same package content for every project, pnpm can reuse existing content from its central store.

For example, imagine three projects using the same version of React:

```mermaid
flowchart TD
    A["Project A"] --> D["React Package"]
    B["Project B"] --> D
    C["Project C"] --> D
    D --> E["Shared Content in pnpm Store"]
```

The projects have their own dependency installations, but identical package files can share storage through filesystem links.

Benefits include:

* Reduced disk usage across projects.
* Less repeated package extraction.
* Faster installation when content is already available.
* Efficient dependency reuse.

The store does not mean that projects share one mutable `node_modules` directory. Each project retains its own dependency structure.

# 🗁 Virtual Store

The virtual store is located inside:

```text
node_modules/.pnpm/
```

It contains package instances arranged with dependency information.

For example, a simplified project might contain:

```text
node_modules/
├── .pnpm/
│   ├── express@4.21.2/
│   ├── lodash@4.17.21/
│   └── accepts@1.3.8/
├── express -> .pnpm/express@4.21.2/node_modules/express
└── lodash -> .pnpm/lodash@4.17.21/node_modules/lodash
```

This is an illustrative structure. Actual directory names and layout can vary based on package versions, peer dependencies, and pnpm configuration.

The virtual store helps pnpm represent dependency relationships while keeping the top-level dependency structure controlled.

# 🗁 Strict Dependency Resolution

Traditional dependency layouts can sometimes allow application code to import packages that were never declared in its own `package.json`.

pnpm uses a more isolated dependency layout by default.

For example:

```json
{
  "dependencies": {
    "express": "^4.21.2"
  }
}
```

The application declares Express but does not declare Lodash.

With pnpm's default dependency layout, the application should not rely on importing Lodash merely because another dependency uses it internally.

Incorrect practice:

```javascript
import _ from "lodash";
```

If the application directly uses Lodash, declare it:

```bash
pnpm add lodash
```

This improves dependency correctness and makes projects easier to maintain.

# 🗁 Dependency Graph

A dependency graph describes how packages depend on other packages.

Consider this example:

```mermaid
flowchart TD
    A["Application"] --> B["Express"]
    A --> C["Lodash"]
    B --> D["Accepts"]
    B --> E["Body Parser"]
    E --> F["Content Type"]
```

The graph distinguishes:

* Direct dependencies: explicitly declared by the application.
* Transitive dependencies: installed because another package requires them.
* Peer dependencies: dependencies expected to be provided by a consuming package or environment.
* Optional dependencies: dependencies that may not be required or installable on every platform.

Understanding this graph helps diagnose dependency conflicts and unexpected package installations.

# 🗁 package.json

The `package.json` file defines project metadata, dependencies, and scripts.

Example:

```json
{
  "name": "my-pnpm-project",
  "version": "1.0.0",
  "private": true,
  "description": "A Node.js application using pnpm",
  "scripts": {
    "dev": "node --watch src/index.js",
    "start": "node src/index.js",
    "test": "node --test"
  },
  "dependencies": {
    "express": "^4.21.2"
  },
  "devDependencies": {
    "typescript": "^5.7.2"
  },
  "packageManager": "pnpm@10.0.0"
}
```

Important properties:

| Property | Purpose |
|---|---|
| `name` | Project or package name |
| `version` | Package version |
| `private` | Prevents accidental publication when set to `true` |
| `scripts` | Defines executable project commands |
| `dependencies` | Runtime dependencies |
| `devDependencies` | Development dependencies |
| `peerDependencies` | Dependencies expected from consumers |
| `optionalDependencies` | Optional packages |
| `packageManager` | Declares the intended package manager and version |

The version in `packageManager` is an example. Use the actual pnpm version selected by the project.

# 🗁 pnpm-lock.yaml

`pnpm-lock.yaml` records the resolved dependency graph.

It helps ensure that different environments install consistent dependency versions.

Example:

```yaml
lockfileVersion: '9.0'

settings:
  autoInstallPeers: true

importers:
  .:
    dependencies:
      express:
        specifier: ^4.21.2
        version: 4.21.2
```

This is a simplified illustrative excerpt. Actual lockfiles contain additional package snapshots, integrity information, peer dependency details, and other metadata.

Important characteristics:

* Generated and maintained by pnpm.
* Records resolved dependency information.
* Supports reproducible installations.
* Should be committed to version control for applications.
* Should not normally be edited manually.

# 🗁 pnpm Store Location

Display the current pnpm store directory:

```bash
pnpm store path
```

Display pnpm configuration:

```bash
pnpm config list
```

The store location can vary depending on operating system, filesystem, and configuration.

Configure a custom store directory:

```bash
pnpm config set store-dir ~/.local/share/pnpm/store
```

Inspect the configured directory:

```bash
pnpm config get store-dir
```

# 🗁 Basic pnpm Commands

Initialize a project:

```bash
pnpm init
```

Install dependencies:

```bash
pnpm install
```

Add a production dependency:

```bash
pnpm add express
```

Add a development dependency:

```bash
pnpm add -D typescript
```

Remove a dependency:

```bash
pnpm remove express
```

Update dependencies:

```bash
pnpm update
```

List installed dependencies:

```bash
pnpm list
```

Check outdated dependencies:

```bash
pnpm outdated
```

Run a project script:

```bash
pnpm run dev
```

# 🗁 pnpm Installation Behavior

When installing dependencies, pnpm generally performs these operations:

1. Reads `package.json`.
2. Reads the existing lockfile.
3. Resolves required packages.
4. Retrieves missing package content from the registry or cache.
5. Stores package content in the content-addressable store.
6. Creates the project's virtual store and dependency links.
7. Updates the lockfile when necessary.

```mermaid
flowchart TD
    A["pnpm install"] --> B["Read package.json"]
    B --> C["Read pnpm-lock.yaml"]
    C --> D["Resolve Dependencies"]
    D --> E{"Package Content Available?"}
    E -->|Yes| F["Reuse Store Content"]
    E -->|No| G["Download Package"]
    G --> H["Add Content to Store"]
    F --> I["Create Dependency Links"]
    H --> I
    I --> J["Update Lockfile if Needed"]
    J --> K["Installation Complete"]
```

# 🗁 pnpm and Node.js Compatibility

pnpm runs on Node.js and supports modern JavaScript development workflows.

Before installing pnpm, check the installed Node.js version:

```bash
node --version
```

Check pnpm:

```bash
pnpm --version
```

Use a Node.js release supported by the pnpm version selected for the project.

For team projects, keep the Node.js and pnpm versions consistent across development machines and CI/CD environments.

# 🗁 pnpm vs npm: Installation Structure

A simplified comparison illustrates the difference between traditional npm dependency layouts and pnpm's default layout.

**Traditional npm-style layout**

```text
node_modules/
├── express/
├── lodash/
└── accepts/
```

**pnpm-style layout**

```text
node_modules/
├── .pnpm/
│   ├── express@4.21.2/
│   ├── lodash@4.17.21/
│   └── accepts@1.3.8/
├── express -> .pnpm/express@4.21.2/node_modules/express
└── lodash -> .pnpm/lodash@4.17.21/node_modules/lodash
```

The pnpm layout makes dependency relationships more explicit and helps prevent accidental access to undeclared dependencies.

# 🗁 When pnpm Is Most Useful

Consider using pnpm when:

* Several projects use overlapping dependencies.
* Disk space is a concern.
* A monorepo contains many applications and libraries.
* Dependency isolation is important.
* Reproducible installations are required.
* CI/CD pipelines repeatedly install similar dependency sets.

# 🗁 Common Misconceptions

**pnpm stores only one copy of every package**

It shares identical package content where possible, but different package versions and different package content still require separate storage.

**All projects share one node_modules directory**

Each project has its own dependency structure. The central store provides reusable package content.

**pnpm-lock.yaml can replace package.json**

The lockfile records resolved dependencies, while `package.json` defines the project's declared metadata, dependencies, and scripts. Both serve different purposes.

**pnpm is incompatible with npm packages**

pnpm works with the npm ecosystem and can install packages from npm-compatible registries.

**pnpm always makes every installation faster**

Performance depends on cache availability, network speed, filesystem behavior, project size, and installation scripts.

# 🗁 Best Practices

* Keep `package.json` and `pnpm-lock.yaml` under version control.
* Declare every package directly imported by application code.
* Use a consistent pnpm version across environments.
* Prefer `pnpm install --frozen-lockfile` in CI/CD.
* Avoid manually modifying `node_modules`.
* Use workspaces for related packages.
* Review dependency updates before merging.
* Avoid unnecessary global package installations.
* Use the pnpm store to understand and manage shared package storage.

# 🗁 Practice Exercises

1. Check the installed Node.js and pnpm versions.
2. Initialize a new pnpm project.
3. Install Express as a production dependency.
4. Install TypeScript as a development dependency.
5. Inspect the generated `package.json`.
6. Examine the `pnpm-lock.yaml` file.
7. Inspect the `node_modules/.pnpm` directory.
8. Display the pnpm store location.
9. Install the same dependency in two separate projects and compare the store behavior.
10. Inspect the dependency graph and identify direct and transitive dependencies.

# 🗁 Quick Reference

| Command | Description |
|---|---|
| `pnpm --version` | Display pnpm version |
| `pnpm init` | Initialize a project |
| `pnpm install` | Install dependencies |
| `pnpm add express` | Add a dependency |
| `pnpm add -D typescript` | Add a development dependency |
| `pnpm remove express` | Remove a dependency |
| `pnpm update` | Update dependencies |
| `pnpm list` | List installed packages |
| `pnpm outdated` | Check outdated packages |
| `pnpm store path` | Display store location |
| `pnpm config list` | Display configuration |
| `pnpm run dev` | Execute a project script |

# 🗁 Conclusion

pnpm combines efficient package storage, dependency isolation, and lockfile-based installation into a modern package management workflow.

Its architecture is particularly valuable for large projects and monorepos where dependency reuse, disk efficiency, and predictable installations are important.
