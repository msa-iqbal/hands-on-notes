# NPM

NPM (Node Package Manager) is the default package manager for Node.js. It provides tools for installing, managing, updating, and publishing JavaScript packages.

NPM is distributed with Node.js and consists of several closely related components:

* **npm CLI:** Command-line interface for managing packages and projects.
* **npm Registry:** Online repository containing public and private JavaScript packages.
* **Package management:** Dependency installation, version management, and package scripts.
* **Package publishing:** Tools for sharing reusable JavaScript libraries and applications.

NPM is widely used in frontend development, backend development, command-line applications, automation, and full-stack JavaScript projects.

# 🗁 What Is a Package?

A package is a reusable collection of JavaScript code and related resources distributed through a package manager.

For example, a project might use:

* `express` for building web servers.
* `react` for building user interfaces.
* `axios` for HTTP requests.
* `typescript` for static type checking.
* `vite` for frontend development and bundling.

Packages can contain:

* JavaScript or TypeScript source files.
* JSON configuration files.
* Type definitions.
* Documentation.
* Executable command-line tools.
* Other package dependencies.

# 🗁 What Is a Package Manager?

A package manager automates the process of obtaining and maintaining software dependencies.

Without a package manager, developers would need to download libraries manually, track versions, resolve dependencies, and organize package files.

NPM handles these tasks through commands such as:

```bash
npm install
npm uninstall
npm update
npm run
npm publish
```

# 🗁 NPM Architecture

NPM works with a project directory, package metadata, a dependency tree, and a package registry.

```mermaid
flowchart TD
    A["Developer"] --> B["npm CLI"]
    B --> C["Project package.json"]
    B --> D["Package Registry"]
    D --> E["Package Tarballs"]
    E --> F["node_modules"]
    C --> G["Dependency Resolution"]
    G --> F
    F --> H["Application"]
    B --> I["Package Scripts"]
    I --> H
```

# 🗁 NPM Registry

The NPM Registry is an online repository where JavaScript packages are published and distributed.

Official registry:

<https://www.npmjs.com/>

Package information can include:

* Package name.
* Version.
* Description.
* Author and maintainers.
* Dependencies.
* Release history.
* Documentation.
* License.
* Repository information.

Search for a package:

```bash
npm search express
```

View package information:

```bash
npm view express
```

View a specific package version:

```bash
npm view express@5.1.0
```

View available versions:

```bash
npm view express versions
```

# 🗁 NPM and Node.js Relationship

Node.js is a JavaScript runtime environment. NPM is a package manager commonly distributed with Node.js.

| Component | Responsibility |
|---|---|
| Node.js | Executes JavaScript outside the browser |
| NPM CLI | Manages packages and project dependencies |
| NPM Registry | Hosts and distributes packages |
| `package.json` | Defines project metadata and dependencies |
| `package-lock.json` | Records the resolved dependency tree |
| `node_modules` | Stores installed packages |

# 🗁 Local and Global Packages

NPM supports two major installation scopes.

**Local installation**

Packages are installed inside the current project.

```bash
npm install express
```

The package is normally placed in:

```text
project/
├── node_modules/
├── package.json
└── package-lock.json
```

Local installation is the recommended approach for application dependencies because each project can maintain its own package versions.

**Global installation**

Packages are installed in a system-wide or user-level location managed by NPM.

```bash
npm install --global typescript
```

Global packages are useful for command-line tools that developers want to run across multiple projects.

Examples:

```bash
npm install -g typescript
npm install -g nodemon
```

Use local development dependencies when a tool should be shared and version-controlled as part of a project.

# 🗁 NPM Installation Overview

NPM is normally installed alongside Node.js.

Check whether Node.js and NPM are available:

```bash
node --version
npm --version
```

If both commands return version numbers, the tools are available.

On Ubuntu, one installation option is the official Node.js distribution for Linux. Other options include version managers such as NVM.

Avoid relying on an old distribution package when a project requires a newer Node.js version.

# 🗁 NPM Configuration

NPM uses configuration settings to control its behavior.

Display the NPM configuration:

```bash
npm config list
```

Display the global configuration:

```bash
npm config list --global
```

Get a configuration value:

```bash
npm config get registry
```

Set the registry:

```bash
npm config set registry https://registry.npmjs.org/
```

Remove a configuration value:

```bash
npm config delete registry
```

Display the default registry:

```bash
npm config get registry
```

The usual public registry is:

```text
https://registry.npmjs.org/
```

# 🗁 NPM Cache

NPM maintains a cache to reduce repeated downloads and improve installation performance.

Display the cache location:

```bash
npm config get cache
```

Verify the cache:

```bash
npm cache verify
```

Clean the cache when necessary:

```bash
npm cache clean --force
```

Cache cleaning should not be a routine maintenance step. Use `npm cache verify` first; NPM's cache is designed to recover from corrupted entries.

# 🗁 NPM Dependency Management

Dependencies are external packages required by a project.

NPM manages several dependency categories:

| Dependency Type | Purpose |
|---|---|
| `dependencies` | Packages required by the application at runtime |
| `devDependencies` | Packages required during development, testing, or building |
| `peerDependencies` | Packages expected to be provided by a consuming project |
| `optionalDependencies` | Packages that may be installed but are not essential |
| `bundledDependencies` | Dependencies included inside a published package |

Install a runtime dependency:

```bash
npm install express
```

Install a development dependency:

```bash
npm install --save-dev typescript
```

Install an optional dependency:

```bash
npm install --save-optional some-package
```

Install a package as a peer dependency declaration:

```bash
npm install --save-peer react
```

The exact command options supported can depend on the installed NPM version. Peer dependencies are particularly important when developing reusable libraries and plugins.

# 🗁 NPM Project Files

A typical NPM project contains:

```text
my-project/
├── node_modules/
├── src/
│   └── index.js
├── package.json
├── package-lock.json
└── .gitignore
```

**`package.json`**

Contains project metadata, scripts, and dependency declarations.

**`package-lock.json`**

Records the exact resolved dependency tree and package integrity information to support reproducible installations.

**`node_modules/`**

Contains installed package files.

**`.gitignore`**

Usually excludes generated dependency directories from version control.

Example `.gitignore`:

```gitignore
node_modules/
.env
dist/
coverage/
```

# 🗁 Basic NPM Workflow

The typical workflow starts with project initialization, followed by dependency installation and development.

```mermaid
flowchart TD
    A["Create Project Directory"] --> B["Initialize NPM"]
    B --> C["Create package.json"]
    C --> D["Install Dependencies"]
    D --> E["Write Application Code"]
    E --> F["Run NPM Scripts"]
    F --> G["Test and Build"]
    G --> H["Commit Project Files"]
    H --> I["Deploy Application"]
```

# 🗁 NPM Command Categories

| Category | Common Commands |
|---|---|
| Project initialization | `npm init`, `npm init -y` |
| Package installation | `npm install`, `npm i` |
| Package removal | `npm uninstall` |
| Package updates | `npm update` |
| Package information | `npm view`, `npm info` |
| Package search | `npm search` |
| Dependency listing | `npm ls` |
| Script execution | `npm run` |
| Package publishing | `npm publish` |
| Registry management | `npm config` |
| Cache management | `npm cache` |
| Security auditing | `npm audit` |

# 🗁 NPM vs Yarn vs pnpm

NPM, Yarn, and pnpm are JavaScript package managers.

| Feature | NPM | Yarn | pnpm |
|---|---|---|---|
| Package installation | Supported | Supported | Supported |
| Lockfile | `package-lock.json` | `yarn.lock` | `pnpm-lock.yaml` |
| Workspaces | Supported | Supported | Supported |
| Dependency management | Supported | Supported | Supported |
| Registry publishing | Supported | Supported | Supported |
| Installation strategy | Traditional `node_modules` | Depends on configuration and version | Content-addressable store with links |
| Built into Node.js distribution | Commonly included | No | No |

Each package manager has its own conventions and lockfile format. Avoid using multiple package managers interchangeably in the same project unless there is a deliberate migration plan.

# 🗁 NPM Use Cases

**Frontend development**

NPM manages frameworks, UI libraries, build tools, and development dependencies.

```bash
npm install react
npm install --save-dev vite
```

**Backend development**

NPM manages server frameworks, database clients, authentication libraries, and other runtime packages.

```bash
npm install express
npm install pg
```

**Testing and automation**

NPM manages testing frameworks, linters, formatters, and automation tools.

```bash
npm install --save-dev vitest
npm install --save-dev eslint
```

**Reusable libraries**

NPM provides the tools to package and publish JavaScript libraries for other developers.

```bash
npm pack
npm publish
```

# 🗁 Best Practices

* Use an actively maintained Node.js release appropriate for the project.
* Keep `package.json` and `package-lock.json` under version control for applications.
* Do not commit `node_modules/` to Git.
* Prefer local project dependencies over unnecessary global installations.
* Use `npm ci` in automated environments when a committed lockfile is available.
* Review dependency changes before merging them.
* Use semantic versioning appropriately.
* Audit dependencies regularly.
* Avoid installing untrusted packages.
* Use a consistent package manager across the team.
* Keep secrets out of `package.json` and source control.
* Document the Node.js and NPM versions required by the project.

# 🗁 Summary

NPM is a fundamental tool in the JavaScript ecosystem. It provides package installation, dependency resolution, project configuration, script execution, and package publishing.

Understanding its architecture and basic terminology makes it easier to work with modern JavaScript applications and development environments.

The next documents will cover NPM installation, project initialization, `package.json`, dependencies, scripts, workspaces, publishing, security, and commonly used commands.
