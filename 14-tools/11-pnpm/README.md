# pnpm

pnpm (Performant npm) is a fast, disk-efficient package manager for JavaScript and Node.js projects.

It provides functionality similar to npm and Yarn while using a different dependency storage and installation model.

pnpm is particularly useful for:

* Managing dependencies efficiently.
* Building monorepos with multiple packages.
* Reducing duplicated package installations.
* Maintaining reproducible dependency installations.
* Managing package versions and lockfiles.
* Improving development and CI/CD workflows.

# 🗁 What Is pnpm?

pnpm is a package manager that installs and manages dependencies for JavaScript projects.

It supports:

* Package installation and removal.
* Dependency version management.
* Package scripts.
* Workspace management.
* Monorepo development.
* Lockfile-based installations.
* Package publishing.
* Dependency security auditing.

# 🗁 Why Use pnpm?

Traditional package managers may store separate copies of the same package across multiple projects.

pnpm uses a content-addressable store to avoid unnecessary duplication.

Important advantages include:

* **Disk efficiency:** Shared package content is stored centrally.
* **Installation performance:** Reuses existing package content.
* **Strict dependency resolution:** Prevents packages from accidentally accessing undeclared dependencies through the project structure.
* **Reproducibility:** Uses `pnpm-lock.yaml` to preserve dependency resolution.
* **Monorepo support:** Provides native workspace functionality.
* **Compatibility:** Supports the Node.js package ecosystem.

# 🗁 How pnpm Works

pnpm uses a central content-addressable store and links package content into project-specific `node_modules` directories.

The exact linking mechanism depends on the operating system and filesystem capabilities.

```mermaid
flowchart TD
    A["Project A"] --> D["Project node_modules"]
    B["Project B"] --> E["Project node_modules"]
    C["Project C"] --> F["Project node_modules"]
    D --> G["pnpm Content-Addressable Store"]
    E --> G
    F --> G
    G --> H["Shared Package Content"]
```

This architecture reduces duplicated package data across projects.

# 🗁 pnpm vs npm vs Yarn

| Feature | npm | pnpm | Yarn |
|---|---|---|---|
| Package management | Yes | Yes | Yes |
| Lockfile | `package-lock.json` | `pnpm-lock.yaml` | `yarn.lock` |
| Central content store | Not its primary model | Yes | Depends on configuration/version |
| Disk efficiency | Good | Excellent for shared content | Depends on configuration |
| Workspace support | Yes | Yes | Yes |
| Strict dependency isolation | Limited by traditional layout | Strong by default | Depends on linker configuration |
| Package publishing | Yes | Yes | Yes |
| Monorepo support | Yes | Strong | Strong |

# 🗁 pnpm Installation Overview

pnpm can be installed through several methods:

* Corepack, where available and supported by the installed Node.js distribution.
* npm.
* Standalone installation scripts.
* Platform-specific package managers.

A common installation method is:

```bash
npm install --global pnpm
```

Check the installed version:

```bash
pnpm --version
```

# 🗁 Basic pnpm Commands

| Task | Command |
|---|---|
| Initialize project | `pnpm init` |
| Install dependencies | `pnpm install` |
| Add dependency | `pnpm add package` |
| Add development dependency | `pnpm add -D package` |
| Remove dependency | `pnpm remove package` |
| Update dependencies | `pnpm update` |
| Run script | `pnpm run script` |
| Execute package binary | `pnpm exec command` |
| List dependencies | `pnpm list` |
| Check outdated packages | `pnpm outdated` |

# 🗁 pnpm Project Structure

A typical pnpm project contains:

```text
my-project/
├── node_modules/
│   └── .pnpm/
├── src/
├── package.json
├── pnpm-lock.yaml
└── pnpm-workspace.yaml
```

The `pnpm-lock.yaml` file records dependency resolution.

The `node_modules/.pnpm/` directory contains the project's virtual store, which organizes package links and package contents.

The `pnpm-workspace.yaml` file defines workspace membership when using a pnpm workspace.

# 🗁 pnpm Development Workflow

A typical workflow includes initializing a project, adding dependencies, developing the application, and installing dependencies from the lockfile.

```mermaid
flowchart TD
    A["Initialize Project"] --> B["Add Dependencies"]
    B --> C["Develop Application"]
    C --> D["Run Tests"]
    D --> E["Build Application"]
    E --> F["Commit pnpm-lock.yaml"]
    F --> G["Install with pnpm install --frozen-lockfile"]
    G --> H["Deploy Application"]
```

# 🗁 When Should You Use pnpm?

pnpm is particularly suitable for:

* Large JavaScript and TypeScript projects.
* Projects containing many dependencies.
* Monorepos with multiple applications and libraries.
* Teams managing several Node.js projects.
* CI/CD environments where installation efficiency matters.
* Projects that benefit from strict dependency isolation.

For small projects, npm remains a perfectly capable choice. The best package manager depends on project requirements, team conventions, and tooling compatibility.

# 🗁 Best Practices

* Commit `pnpm-lock.yaml` to version control.
* Use the same pnpm version across development and CI environments.
* Use `pnpm install --frozen-lockfile` in CI/CD.
* Prefer project-local dependencies over unnecessary global installations.
* Use workspaces to organize related packages.
* Avoid manually modifying generated lockfiles.
* Review dependency updates before merging.
* Keep Node.js and pnpm versions compatible.
* Use package scripts for repeatable development tasks.

# 🗁 Learning Roadmap

The pnpm documentation in this section follows this order:

| File | Topic |
|---|---|
| `01-pnpm-fundamentals.md` | Core concepts and architecture |
| `02-installation.md` | Installation and setup |
| `03-package-management.md` | Adding, removing, and managing packages |
| `04-dependencies.md` | Dependency types and resolution |
| `05-pnpm-lockfile.md` | Lockfile and reproducible installations |
| `06-pnpm-workspaces.md` | Workspace configuration |
| `07-monorepos.md` | Monorepo architecture and management |
| `08-pnpm-scripts.md` | Script execution and automation |
| `09-pnpm-security.md` | Dependency security |
| `10-pnpm-commands.md` | Command reference |

# 🗁 Conclusion

pnpm is a modern JavaScript package manager designed around efficient package storage, reliable dependency management, and strong workspace support.

Its content-addressable storage model makes it especially useful for teams and monorepos that manage multiple JavaScript projects.
