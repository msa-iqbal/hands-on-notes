# pnpm Workspaces

pnpm Workspaces provide a built-in way to manage multiple related packages within a single repository. They allow applications and libraries to share dependencies, reference one another, and execute commands across selected packages.

Workspaces are commonly used in monorepositories containing multiple applications, shared libraries, backend services, frontend applications, and development tools.

# 🗁 Learning Objectives

By the end of this document, you will understand how to:

* Configure a pnpm workspace.
* Organize applications and shared packages.
* Install dependencies across workspace packages.
* Reference local packages using the workspace protocol.
* Execute commands across selected packages.
* Use package filters and dependency selectors.
* Manage shared dependencies and catalogs.
* Troubleshoot common workspace problems.

# 🗁 What Is a Workspace?

A workspace is a collection of related packages managed together by pnpm.

Each package has its own `package.json`, but the packages share a common workspace configuration and can use a centralized lockfile.

Example:

```text
my-project/
├── package.json
├── pnpm-lock.yaml
├── pnpm-workspace.yaml
├── node_modules/
├── apps/
│   ├── api/
│   │   └── package.json
│   └── web/
│       └── package.json
└── packages/
    └── shared/
        └── package.json
```

In this structure:

* `apps/api` is an application package.
* `apps/web` is another application package.
* `packages/shared` is a reusable library.
* The root directory manages the workspace.

# 🗁 Workspace vs Monorepo

These terms are related but describe different concepts.

| Concept | Meaning |
|---|---|
| Workspace | A package-management mechanism for managing multiple packages together |
| Monorepo | A repository strategy that stores multiple projects or packages in one repository |
| pnpm workspace | pnpm's built-in implementation for managing workspace packages |

A monorepo can use pnpm workspaces, but the terms are not interchangeable.

# 🗁 Workspace Configuration

pnpm identifies a workspace through a `pnpm-workspace.yaml` file located at the repository root.

Create the file:

```yaml
packages:
  - "apps/*"
  - "packages/*"
```

The `packages` property defines which directories contain workspace packages.

Common glob patterns:

| Pattern | Description |
|---|---|
| `apps/*` | Packages directly inside `apps/` |
| `packages/*` | Packages directly inside `packages/` |
| `packages/**` | Packages inside nested directories under `packages/` |
| `!packages/experimental` | Excludes a matching package directory |

Example with exclusions:

```yaml
packages:
  - "apps/*"
  - "packages/**"
  - "!packages/experimental"
```

The root package itself is managed separately and does not need to be included in the `packages` list.

# 🗁 Root Package Configuration

The workspace root should contain a `package.json`.

Example:

```json
{
  "name": "my-workspace",
  "private": true,
  "packageManager": "pnpm@10.0.0",
  "scripts": {
    "build": "pnpm -r --if-present run build",
    "test": "pnpm -r --if-present run test",
    "lint": "pnpm -r --if-present run lint"
  }
}
```

Important properties:

| Property | Purpose |
|---|---|
| `name` | Identifies the root package |
| `private` | Prevents accidental publication of the root package |
| `packageManager` | Declares the intended package-manager version |
| `scripts` | Defines commands for workspace-level operations |

The version shown is an example. Use the pnpm version selected for your project.

# 🗁 Workspace Package Structure

Each workspace package should have its own `package.json`.

Example:

```text
my-project/
├── package.json
├── pnpm-workspace.yaml
├── apps/
│   ├── api/
│   │   └── package.json
│   └── web/
│       └── package.json
└── packages/
    └── shared/
        └── package.json
```

API package:

```json
{
  "name": "@my-app/api",
  "version": "1.0.0",
  "scripts": {
    "dev": "node src/index.js",
    "build": "tsc",
    "test": "vitest"
  }
}
```

Web package:

```json
{
  "name": "@my-app/web",
  "version": "1.0.0",
  "scripts": {
    "dev": "vite",
    "build": "vite build"
  }
}
```

Shared package:

```json
{
  "name": "@my-app/shared",
  "version": "1.0.0",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "scripts": {
    "build": "tsc"
  }
}
```

Package names must be unique within the workspace if they are used as package identifiers in filters and dependency declarations.

# 🗁 Installing Workspace Dependencies

Run the following command from the workspace root:

```bash
pnpm install
```

pnpm discovers the configured workspace packages and installs their dependencies.

The installation process generally:

1. Reads the root `package.json`.
2. Reads workspace package manifests.
3. Resolves dependency versions.
4. Updates the shared lockfile.
5. Creates package-level dependency links.
6. Links compatible local workspace dependencies when configured or explicitly requested.

A typical workspace has one root `pnpm-lock.yaml`.

# 🗁 Adding Dependencies to the Root

Use `-w` or `--workspace-root` to explicitly add a dependency to the workspace root.

Install a development dependency:

```bash
pnpm add -Dw typescript
```

Install a regular dependency:

```bash
pnpm add -w dotenv
```

Install a package at the root:

```bash
pnpm add -w eslint prettier
```

The root package is useful for shared development tools, build utilities, and repository-level scripts.

# 🗁 Adding Dependencies to a Specific Package

Use `--filter` to target a workspace package.

```bash
pnpm --filter @my-app/api add express
```

Add a development dependency:

```bash
pnpm --filter @my-app/api add -D typescript
```

Add multiple dependencies:

```bash
pnpm --filter @my-app/web add react react-dom
```

Remove a dependency:

```bash
pnpm --filter @my-app/api remove express
```

Update dependencies:

```bash
pnpm --filter @my-app/api update
```

# 🗁 The Workspace Protocol

The workspace protocol explicitly declares that a dependency must resolve to a local workspace package.

Example:

```json
{
  "dependencies": {
    "@my-app/shared": "workspace:*"
  }
}
```

This tells pnpm to use the local workspace package named `@my-app/shared`.

The workspace protocol prevents pnpm from silently substituting a registry package when the requested local workspace package cannot satisfy the declaration.

# 🗁 Workspace Protocol Versions

Different workspace ranges express different version intentions.

| Protocol | Meaning |
|---|---|
| `workspace:*` | Use the local workspace package without a version range restriction |
| `workspace:^` | Use the local package with a caret-compatible version range |
| `workspace:~` | Use the local package with a tilde-compatible version range |
| `workspace:^1.0.0` | Require a local package satisfying the specified range |

Example:

```json
{
  "dependencies": {
    "@my-app/shared": "workspace:^"
  }
}
```

If the local package has version `1.2.0`, pnpm uses that local package during workspace development.

When publishing a package, pnpm converts workspace protocol references into ordinary version specifications suitable for registry consumers.

For example, a dependency declared as:

```json
{
  "dependencies": {
    "@my-app/shared": "workspace:^"
  }
}
```

can be transformed into:

```json
{
  "dependencies": {
    "@my-app/shared": "^1.2.0"
  }
}
```

The exact published version range depends on the workspace protocol and the local package version.

# 🗁 Referencing Workspace Packages

Suppose the shared package has this name:

```json
{
  "name": "@my-app/shared",
  "version": "1.0.0"
}
```

Add it to the API package:

```bash
pnpm --filter @my-app/api add @my-app/shared@workspace:*
```

The API package manifest will contain:

```json
{
  "name": "@my-app/api",
  "dependencies": {
    "@my-app/shared": "workspace:*"
  }
}
```

You can then import it using its package name:

```javascript
import { formatDate } from "@my-app/shared";
```

The shared package must expose the relevant module entry points, and its build output must exist when required by the consuming application.

# 🗁 Workspace Dependency Flow

The following diagram shows how an application can depend on a shared package.

```mermaid
flowchart TD
    A["Workspace Root"] --> B["API Application"]
    A --> C["Web Application"]
    A --> D["Shared Package"]

    B --> D
    C --> D

    D --> E["Reusable Functions"]
    D --> F["Shared Types"]
    D --> G["Common Utilities"]
```

# 🗁 Filtering Workspace Packages

The `--filter` option selects workspace packages by name, directory, or dependency relationships.

Run a command in a selected package:

```bash
pnpm --filter @my-app/api run build
```

Run a script in multiple selected packages:

```bash
pnpm --filter "@my-app/*" run test
```

Filter by directory:

```bash
pnpm --filter "./apps/api" run build
```

Run a script in all workspace packages:

```bash
pnpm -r run build
```

# 🗁 Filtering by Package Name

Select a package by its exact name:

```bash
pnpm --filter @my-app/api run dev
```

Select a package using a name pattern:

```bash
pnpm --filter "@my-app/*" run build
```

Quote wildcard expressions to prevent shell expansion.

# 🗁 Filtering by Directory

Select a package by its location:

```bash
pnpm --filter "./apps/web" run build
```

Select packages under a directory pattern:

```bash
pnpm --filter "./packages/*" run test
```

Directory filters are useful when package names are not known or when targeting packages by repository structure.

# 🗁 Selecting Dependencies

The `...` suffix selects a package and its workspace dependencies.

```bash
pnpm --filter "@my-app/api..." run build
```

This selects:

* `@my-app/api`
* Workspace packages required by `@my-app/api`

It is useful when building an application together with its internal libraries.

# 🗁 Selecting Dependents

The `...` prefix selects a package and its workspace dependents.

```bash
pnpm --filter "...@my-app/shared" run test
```

This selects:

* `@my-app/shared`
* Workspace packages that depend on it

This is useful when a shared library changes and you need to test its consumers.

# 🗁 Combining Dependency Selectors

You can combine dependency and dependent selectors.

```bash
pnpm --filter "...@my-app/shared..." run build
```

This selects the shared package, its workspace dependencies, and its workspace dependents.

Use this carefully because the selected package set can become large.

# 🗁 Filtering Changed Packages

pnpm supports selecting packages changed since a Git reference.

Example:

```bash
pnpm --filter "...[origin/main]" run test
```

This selects packages changed since `origin/main` and their workspace dependents.

Another example:

```bash
pnpm --filter "[origin/main]" run build
```

This selects packages changed since the specified Git reference without automatically including their dependents.

Ensure the Git reference exists locally before running these commands.

# 🗁 Excluding Packages

Use `!` to exclude packages from a filter selection.

Example:

```bash
pnpm --filter "@my-app/*" --filter "!@my-app/web" run build
```

This selects matching `@my-app` packages except `@my-app/web`.

Quote the exclusion pattern so that the shell passes it to pnpm.

# 🗁 Running Scripts Across Workspaces

Use recursive execution to run commands across workspace packages.

Run build scripts:

```bash
pnpm -r run build
```

Run tests:

```bash
pnpm -r run test
```

Skip packages without the requested script:

```bash
pnpm -r --if-present run lint
```

The `--if-present` option prevents a missing script from causing the recursive command to fail solely because that package does not define it.

# 🗁 Recursive Execution Options

| Option | Purpose |
|---|---|
| `-r` | Enables recursive execution |
| `--recursive` | Long form of `-r` |
| `--if-present` | Skips packages without the requested script |
| `--parallel` | Runs tasks concurrently without waiting for dependency order |
| `--stream` | Streams output from child processes |
| `--workspace-concurrency` | Controls the number of concurrent workspace tasks |

Examples:

```bash
pnpm -r --if-present run build
```

```bash
pnpm -r --parallel run lint
```

```bash
pnpm -r --stream run dev
```

```bash
pnpm -r --workspace-concurrency=2 run test
```

Use `--parallel` when tasks are independent. Avoid it when a consumer must wait for a dependency package to build first.

# 🗁 Dependency-Aware Execution

Recursive workspace commands normally respect workspace dependency order when task execution is configured for topological sorting.

For example, if the API depends on the shared package, the shared package should be built before the API.

```bash
pnpm -r run build
```

The dependency relationship is:

```mermaid
flowchart TD
    A["Shared Package Build"] --> B["API Build"]
    A --> C["Web Build"]
```

Topological execution is useful for build pipelines because it prevents applications from running before their required workspace dependencies are ready.

The `--parallel` option intentionally removes dependency-order waiting, so use it only for independent tasks.

# 🗁 Shared Development Dependencies

Tools used by multiple workspace packages can be installed at the root.

Example:

```bash
pnpm add -Dw typescript eslint prettier
```

This avoids maintaining duplicate development-tool declarations in every package.

However, a package should declare dependencies that it needs to build, test, or run correctly in its own supported environment.

Do not rely on accidental access to root dependencies as a substitute for declaring a package's actual runtime dependencies.

# 🗁 Peer Dependencies in Workspaces

Peer dependencies describe dependencies expected to be provided by the consuming environment.

Example:

```json
{
  "name": "@my-app/ui",
  "peerDependencies": {
    "react": "^18.0.0 || ^19.0.0"
  },
  "devDependencies": {
    "react": "^19.0.0"
  }
}
```

A shared workspace package may use React as a peer dependency while keeping a development copy for its own testing and compilation.

pnpm also provides workspace settings that affect peer dependency resolution. One such setting is `resolve-peers-from-workspace-root`.

Example configuration:

```yaml
packages:
  - "apps/*"
  - "packages/*"

resolvePeersFromWorkspaceRoot: true
```

With this setting enabled, dependencies from the workspace root can participate in resolving peer dependencies for workspace packages.

Keep peer dependency requirements explicit and compatible with the applications consuming the package.

# 🗁 Shared Workspace Lockfile

pnpm normally uses a shared lockfile for the workspace.

```text
my-project/
├── package.json
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
├── apps/
│   ├── api/
│   └── web/
└── packages/
    └── shared/
```

The root lockfile records dependency resolution for the workspace packages.

Benefits include:

* Consistent dependency versions.
* Centralized dependency resolution.
* Easier CI installation.
* Smaller duplication of lockfile metadata.
* More predictable workspace installations.

Avoid manually editing the lockfile unless you understand its structure and have a specific reason to do so.

# 🗁 Workspace Package Linking

pnpm can link local workspace packages instead of installing matching packages from a registry.

Two important concepts are:

| Feature | Purpose |
|---|---|
| `workspace:` protocol | Explicitly requires a local workspace package |
| `link-workspace-packages` | Controls automatic linking of compatible local workspace packages |

The workspace protocol is the clearer choice when a package must always use a local workspace dependency.

Example:

```json
{
  "dependencies": {
    "@my-app/shared": "workspace:*"
  }
}
```

Automatic linking behavior can be configured in `.npmrc`:

```ini
link-workspace-packages=true
```

When automatic linking is enabled, pnpm can link compatible local packages according to the configured resolution behavior.

For critical internal dependencies, explicitly using `workspace:` avoids ambiguity.

# 🗁 Injected Workspace Dependencies

By default, workspace dependencies are commonly linked through the workspace's package directory.

For certain workflows, pnpm can inject a workspace package into the virtual store rather than relying on a direct directory link.

This can be useful when different consumers need separate dependency contexts or when working with packages that require isolated dependency layouts.

Example:

```json
{
  "name": "@my-app/api",
  "dependencies": {
    "@my-app/shared": "workspace:*"
  },
  "dependenciesMeta": {
    "@my-app/shared": {
      "injected": true
    }
  }
}
```

Injected dependencies have additional synchronization considerations. When the source package changes, ensure the injected copy is refreshed according to the configured pnpm behavior.

Use this feature only when the workspace dependency layout requires it.

# 🗁 Workspace Catalogs

Catalogs provide a centralized way to define dependency version specifications for multiple workspace packages.

They are supported in modern pnpm releases. Verify the installed pnpm version before using them.

Define a default catalog in `pnpm-workspace.yaml`:

```yaml
packages:
  - "apps/*"
  - "packages/*"

catalog:
  react: ^19.0.0
  react-dom: ^19.0.0
  typescript: ^5.0.0
```

Use catalog references in a package manifest:

```json
{
  "name": "@my-app/web",
  "dependencies": {
    "react": "catalog:",
    "react-dom": "catalog:"
  },
  "devDependencies": {
    "typescript": "catalog:"
  }
}
```

The `catalog:` specifier refers to the default catalog.

You can also define named catalogs:

```yaml
packages:
  - "apps/*"
  - "packages/*"

catalogs:
  frontend:
    react: ^19.0.0
    react-dom: ^19.0.0

  backend:
    express: ^5.0.0
    zod: ^3.0.0
```

Reference a named catalog:

```json
{
  "name": "@my-app/api",
  "dependencies": {
    "express": "catalog:backend",
    "zod": "catalog:backend"
  }
}
```

Catalogs make it easier to maintain consistent dependency specifications across packages.

# 🗁 Practical Workspace Example

Let's build a small workspace with an API, a web application, and a shared library.

# 🗁 Project Structure

```text
my-workspace/
├── package.json
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
├── apps/
│   ├── api/
│   │   ├── package.json
│   │   └── src/
│   │       └── index.js
│   └── web/
│       ├── package.json
│       └── src/
│           └── index.js
└── packages/
    └── shared/
        ├── package.json
        └── src/
            └── index.js
```

# 🗁 Create the Root Package

Create `package.json`:

```json
{
  "name": "my-workspace",
  "private": true,
  "packageManager": "pnpm@10.0.0",
  "scripts": {
    "build": "pnpm -r --if-present run build",
    "test": "pnpm -r --if-present run test"
  }
}
```

# 🗁 Create Workspace Configuration

Create `pnpm-workspace.yaml`:

```yaml
packages:
  - "apps/*"
  - "packages/*"
```

# 🗁 Create the Shared Package

Create `packages/shared/package.json`:

```json
{
  "name": "@my-app/shared",
  "version": "1.0.0",
  "main": "./src/index.js",
  "exports": {
    ".": "./src/index.js"
  }
}
```

Create `packages/shared/src/index.js`:

```javascript
export function greet(name) {
  return `Hello, ${name}!`;
}
```

# 🗁 Create the API Package

Create `apps/api/package.json`:

```json
{
  "name": "@my-app/api",
  "version": "1.0.0",
  "type": "module",
  "dependencies": {
    "@my-app/shared": "workspace:*"
  },
  "scripts": {
    "start": "node src/index.js"
  }
}
```

Create `apps/api/src/index.js`:

```javascript
import { greet } from "@my-app/shared";

console.log(greet("API"));
```

# 🗁 Create the Web Package

Create `apps/web/package.json`:

```json
{
  "name": "@my-app/web",
  "version": "1.0.0",
  "type": "module",
  "dependencies": {
    "@my-app/shared": "workspace:*"
  },
  "scripts": {
    "start": "node src/index.js"
  }
}
```

Create `apps/web/src/index.js`:

```javascript
import { greet } from "@my-app/shared";

console.log(greet("Web Application"));
```

# 🗁 Install Workspace Dependencies

From the root directory:

```bash
pnpm install
```

# 🗁 Run the API

```bash
pnpm --filter @my-app/api run start
```

Expected output:

```text
Hello, API!
```

# 🗁 Run the Web Application

```bash
pnpm --filter @my-app/web run start
```

Expected output:

```text
Hello, Web Application!
```

# 🗁 Run Both Applications

```bash
pnpm --filter "@my-app/{api,web}" run start
```

This selects both applications.

# 🗁 Workspace Installation and Execution Flow

```mermaid
flowchart TD
    A["Create Workspace Root"] --> B["Create pnpm-workspace.yaml"]
    B --> C["Create Package Manifests"]
    C --> D["Declare Workspace Dependencies"]
    D --> E["Run pnpm install"]
    E --> F["Generate or Update Lockfile"]
    F --> G["Link Workspace Packages"]
    G --> H["Run Package Scripts"]
```

# 🗁 Common Workspace Commands

| Command | Description |
|---|---|
| `pnpm install` | Install workspace dependencies |
| `pnpm -r run build` | Build all packages with a build script |
| `pnpm -r --if-present run test` | Run tests where available |
| `pnpm --filter @my-app/api run dev` | Run a script in one package |
| `pnpm --filter "@my-app/*" run build` | Build matching packages |
| `pnpm --filter @my-app/api add express` | Add a dependency to the API |
| `pnpm --filter @my-app/api remove express` | Remove a dependency from the API |
| `pnpm add -Dw typescript` | Add a root development dependency |
| `pnpm --filter "@my-app/api..." run build` | Build a package and its workspace dependencies |
| `pnpm --filter "...@my-app/shared" run test` | Test a package and its workspace dependents |

# 🗁 Troubleshooting Workspace Problems

# 🗁 Workspace Package Not Found

**Problem:**

```text
No matching version found for @my-app/shared
```

**Possible causes:**

* The package is missing from the workspace.
* The package directory does not match the workspace glob.
* The package name is incorrect.
* The dependency does not use the intended workspace protocol.

**Solution:**

Check the workspace configuration:

```yaml
packages:
  - "apps/*"
  - "packages/*"
```

Check the package name:

```json
{
  "name": "@my-app/shared"
}
```

Check the dependency declaration:

```json
{
  "dependencies": {
    "@my-app/shared": "workspace:*"
  }
}
```

Then run:

```bash
pnpm install
```

# 🗁 Workspace Version Mismatch

**Problem:**

The local package version does not satisfy the declared workspace range.

**Solution:**

Check the package version:

```json
{
  "name": "@my-app/shared",
  "version": "1.0.0"
}
```

Use an appropriate workspace dependency declaration:

```json
{
  "dependencies": {
    "@my-app/shared": "workspace:*"
  }
}
```

Use `workspace:^` or an explicit workspace version range when version compatibility is important.

# 🗁 Filter Matches No Packages

**Problem:**

```text
No projects matched the filters
```

**Possible causes:**

* Incorrect package name.
* Incorrect directory path.
* Missing workspace package configuration.
* Incorrect wildcard expression.

**Solution:**

Inspect package names and paths, then try:

```bash
pnpm --filter @my-app/api run
```

Use a quoted wildcard:

```bash
pnpm --filter "@my-app/*" run build
```

# 🗁 Command Runs in the Wrong Directory

**Problem:**

A command adds a dependency to the root instead of an application package.

**Solution:**

Use an explicit package filter:

```bash
pnpm --filter @my-app/api add express
```

Use `-w` only when the dependency belongs in the root package:

```bash
pnpm add -Dw typescript
```

# 🗁 Workspace Script Fails Because a Dependency Is Not Built

**Problem:**

An application imports a workspace library whose build output does not exist.

**Solution:**

Run the build recursively in dependency order:

```bash
pnpm -r run build
```

Alternatively, build the application together with its dependencies:

```bash
pnpm --filter "@my-app/api..." run build
```

Ensure the shared package has a valid build script and correct module entry points.

# 🗁 Peer Dependency Problems

**Problem:**

A workspace package reports incompatible peer dependencies.

**Solution:**

Inspect the package's peer dependency requirements and the versions supplied by consuming applications.

Example:

```json
{
  "peerDependencies": {
    "react": "^18.0.0 || ^19.0.0"
  }
}
```

Install a compatible React version in the application that consumes the package.

Do not suppress peer dependency problems without understanding the compatibility issue.

# 🗁 Injected Package Changes Are Not Reflected

**Problem:**

A consumer does not see changes from an injected workspace dependency.

**Solution:**

Check the `dependenciesMeta.injected` configuration and the installed pnpm version.

Review the package synchronization behavior and reinstall or refresh the workspace dependency when necessary.

# 🗁 Lockfile Installation Problems

**Problem:**

A workspace installation fails because the lockfile is inconsistent with package manifests.

**Solution:**

Run:

```bash
pnpm install
```

Review the resulting `pnpm-lock.yaml` changes.

For CI environments, use:

```bash
pnpm install --frozen-lockfile
```

Commit the updated lockfile after validating the dependency changes.

# 🗁 Best Practices

* Keep `pnpm-workspace.yaml` in the repository root.
* Set `"private": true` in the root `package.json`.
* Give every workspace package a unique and meaningful name.
* Use `workspace:*`, `workspace:^`, or `workspace:~` for explicit local dependencies.
* Keep shared tooling in root development dependencies when appropriate.
* Declare actual runtime dependencies in the packages that require them.
* Use `--filter` for targeted operations.
* Use dependency-aware recursive execution for build pipelines.
* Avoid `--parallel` when package build order matters.
* Keep the workspace lockfile committed to version control.
* Use catalogs when centralized version specifications improve consistency.
* Keep application packages separate from reusable libraries.
* Test package publishing when workspace packages are intended for external consumers.
* Pin the pnpm version through the root `packageManager` field and use a consistent version in development and CI.

# 🗁 Practice Exercises

**Exercise 1: Create a Workspace**

Create a repository with:

* `apps/api`
* `apps/web`
* `packages/shared`

Configure the workspace using `pnpm-workspace.yaml`.

**Exercise 2: Add Shared Dependencies**

Add TypeScript to the workspace root as a development dependency.

**Exercise 3: Reference a Local Package**

Create a package named `@demo/utils` and add it to the API using `workspace:*`.

**Exercise 4: Use Package Filters**

Run the following operations:

* Build only the API.
* Test all packages.
* Build all packages under `packages/`.
* Build the API and its workspace dependencies.

**Exercise 5: Dependency-Aware Execution**

Make the web application depend on the shared package.

Run recursive build commands and verify that dependencies are built before their consumers.

**Exercise 6: Configure a Catalog**

Define a catalog containing TypeScript and ESLint. Reference those dependencies from at least two workspace packages.

# 🗁 Knowledge Check

1. What is the purpose of `pnpm-workspace.yaml`?
2. What is the difference between a workspace and a monorepo?
3. Why should the workspace root usually be private?
4. What does `workspace:*` mean?
5. How do you add a dependency to a specific workspace package?
6. What does `pnpm -r run build` do?
7. What is the purpose of `--filter`?
8. What is the difference between `--parallel` and dependency-aware recursive execution?
9. Why is a shared workspace lockfile useful?
10. What problem do workspace catalogs solve?

# 🗁 Summary

pnpm Workspaces provide a structured way to manage multiple related packages in a single repository.

The key concepts are:

* `pnpm-workspace.yaml` defines workspace package locations.
* Each workspace package has its own `package.json`.
* `pnpm install` manages dependencies across the workspace.
* The `workspace:` protocol explicitly references local packages.
* `--filter` targets specific packages and dependency relationships.
* Recursive commands execute scripts across workspace packages.
* Dependency-aware execution helps maintain correct build order.
* Shared lockfiles and catalogs improve dependency consistency.

With these features, pnpm can manage complex multi-package projects while keeping dependency installation and workspace operations organized.
