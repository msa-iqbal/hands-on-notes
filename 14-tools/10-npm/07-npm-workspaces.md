# NPM Workspaces

NPM Workspaces provide a built-in mechanism for managing multiple packages within a single repository. They allow developers to organize related applications, libraries, and tools into a monorepo while sharing dependency management through one root project.

Workspaces simplify package installation, dependency linking, script execution, and local package development without requiring separate repositories for every package.

# 🗁 What Are NPM Workspaces?

An npm workspace is a package managed as part of a larger npm project.

For example, a repository may contain:

* A frontend application.
* A backend API.
* A shared utility library.
* A common configuration package.

Instead of managing each package independently, workspaces allow them to be managed from a single root `package.json`.

# 🗁 Monorepo Architecture

A monorepo stores multiple related projects in one version-controlled repository.

Example:

```text
my-monorepo/
├── package.json
├── package-lock.json
├── node_modules/
├── apps/
│   ├── web/
│   │   └── package.json
│   └── api/
│       └── package.json
└── packages/
    └── shared/
        └── package.json
```

Each workspace has its own `package.json`, but the root project manages the workspace configuration and dependency installation.

# 🗁 Configuring Workspaces

To configure workspaces, define the `workspaces` property in the root `package.json`.

```json
{
  "name": "my-monorepo",
  "version": "1.0.0",
  "private": true,
  "workspaces": [
    "apps/*",
    "packages/*"
  ]
}
```

Explanation:

| Property | Description |
|---|---|
| `name` | Root project name |
| `version` | Root project version |
| `private` | Prevents accidental publication of the root package |
| `workspaces` | Defines workspace package locations |

The patterns identify directories containing workspace packages.

Npm discovers packages by locating their `package.json` files.

# 🗁 Creating Workspace Packages

Create a frontend workspace:

```bash
mkdir -p apps/web
```

Create `apps/web/package.json`:

```json
{
  "name": "@my-app/web",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "node --watch server.js",
    "build": "node --check server.js"
  }
}
```

Create a backend workspace:

```bash
mkdir -p apps/api
```

Create `apps/api/package.json`:

```json
{
  "name": "@my-app/api",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "node --watch server.js",
    "build": "node --check server.js"
  }
}
```

Create a shared package:

```bash
mkdir -p packages/shared
```

Create `packages/shared/package.json`:

```json
{
  "name": "@my-app/shared",
  "version": "1.0.0",
  "private": true,
  "main": "index.js",
  "exports": {
    ".": "./index.js"
  }
}
```

The package names uniquely identify the workspace packages.

# 🗁 Installing Workspace Dependencies

Run the installation command from the repository root:

```bash
npm install
```

Npm installs dependencies for the root project and configured workspaces.

It generally creates a shared root `node_modules` directory and links local workspace packages where appropriate.

Example:

```text
my-monorepo/
├── package.json
├── package-lock.json
├── node_modules/
│   ├── @my-app/
│   │   ├── api -> ../../apps/api
│   │   ├── web -> ../../apps/web
│   │   └── shared -> ../../packages/shared
│   └── eslint/
├── apps/
│   ├── web/
│   └── api/
└── packages/
    └── shared/
```

The exact dependency layout may vary depending on the dependency graph and npm's installation strategy.

# 🗁 Adding Dependencies to a Workspace

Use the `--workspace` option to target a specific package.

**Install a dependency in the frontend**

```bash
npm install react --workspace=@my-app/web
```

**Install a development dependency in the backend**

```bash
npm install --save-dev eslint --workspace=@my-app/api
```

**Install a dependency in the shared package**

```bash
npm install lodash --workspace=@my-app/shared
```

Npm updates the appropriate workspace's `package.json` and the root lockfile.

# 🗁 Installing Dependencies in All Workspaces

To install a dependency in every configured workspace:

```bash
npm install lodash --workspaces
```

To install a development dependency:

```bash
npm install --save-dev prettier --workspaces
```

Use this carefully: a dependency is not necessarily needed by every package.

To install a dependency only in the root project, use:

```bash
npm install --save-dev typescript --workspace-root
```

# 🗁 Running Workspace Scripts

Npm supports running scripts in individual workspaces.

**Run the frontend development server**

```bash
npm run dev --workspace=@my-app/web
```

**Build the backend**

```bash
npm run build --workspace=@my-app/api
```

**Run scripts across all workspaces**

```bash
npm run build --workspaces
```

Npm executes the matching script in each selected workspace.

If a workspace does not define the requested script, npm may report an error. Use `--if-present` when the script is optional:

```bash
npm run lint --workspaces --if-present
```

**Include the root project**

```bash
npm run build --workspaces --include-workspace-root
```

This includes the root package when executing the workspace command.

# 🗁 Selecting Workspaces by Package Name

The `--workspace` option accepts a workspace name or path.

By package name:

```bash
npm run test --workspace=@my-app/web
```

By directory path:

```bash
npm run test --workspace=apps/web
```

You can also select multiple workspaces:

```bash
npm run build \
  --workspace=@my-app/web \
  --workspace=@my-app/api
```

This is useful when a command should target only a subset of the repository.

# 🗁 Workspace Dependencies

One workspace can depend on another workspace.

For example, the frontend and backend may both use a shared package.

The shared package:

```json
{
  "name": "@my-app/shared",
  "version": "1.0.0",
  "private": true,
  "exports": {
    ".": "./index.js"
  }
}
```

The frontend package:

```json
{
  "name": "@my-app/web",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "@my-app/shared": "^1.0.0"
  }
}
```

Install the local workspace dependency:

```bash
npm install @my-app/shared --workspace=@my-app/web
```

When npm recognizes a matching local workspace package, it links that package instead of fetching it from the registry.

The dependency version range must be compatible with the local workspace version for npm's default workspace linking behavior.

# 🗁 Workspace Linking

Npm uses symbolic links to connect workspace packages.

For example:

```text
node_modules/
└── @my-app/
    └── shared -> ../../packages/shared
```

This allows the consuming package to import the local package using its package name.

Example:

```javascript
import { formatDate } from "@my-app/shared";
```

The package must expose the requested module through a valid entry point or `exports` configuration.

**Benefits of workspace linking**

* Local package changes are available without repeatedly publishing packages.
* Dependencies can be managed centrally.
* Packages can share code through normal package imports.
* Developers can test changes across related packages.

# 🗁 Building Workspace Packages

A shared package may need to be built before applications that depend on it.

For example:

```text
packages/shared/
├── package.json
├── src/
│   └── index.ts
└── dist/
```

The shared package might define:

```json
{
  "name": "@my-app/shared",
  "version": "1.0.0",
  "scripts": {
    "build": "tsc"
  }
}
```

The frontend can define:

```json
{
  "name": "@my-app/web",
  "version": "1.0.0",
  "scripts": {
    "build": "vite build"
  }
}
```

Build the shared package:

```bash
npm run build --workspace=@my-app/shared
```

Then build the frontend:

```bash
npm run build --workspace=@my-app/web
```

**Important:** Npm does not automatically guarantee that dependency workspaces are built in the correct order. Use an explicit build sequence or a task orchestration tool when package dependencies require ordered builds.

# 🗁 Workspace Script Orchestration

A root project can define scripts that operate across the repository.

Root `package.json`:

```json
{
  "name": "my-monorepo",
  "private": true,
  "workspaces": [
    "apps/*",
    "packages/*"
  ],
  "scripts": {
    "build": "npm run build --workspaces --if-present",
    "test": "npm run test --workspaces --if-present",
    "lint": "npm run lint --workspaces --if-present",
    "clean": "npm run clean --workspaces --if-present"
  }
}
```

Execute:

```bash
npm run build
npm test
npm run lint
npm run clean
```

Each root command delegates to matching workspace scripts.

# 🗁 Workspace Execution Flow

```mermaid
flowchart TD
    A["Run npm command from root"] --> B["Read root package.json"]
    B --> C["Discover configured workspaces"]
    C --> D["Select target workspace or workspaces"]
    D --> E["Resolve workspace dependencies"]
    E --> F["Execute matching scripts"]
    F --> G["Collect command results"]
```

# 🗁 Workspace Configuration Patterns

Npm supports workspace definitions using directory paths and glob patterns.

**Explicit directories**

```json
{
  "workspaces": [
    "apps/web",
    "apps/api",
    "packages/shared"
  ]
}
```

**Wildcard patterns**

```json
{
  "workspaces": [
    "apps/*",
    "packages/*"
  ]
}
```

**Nested workspace patterns**

```json
{
  "workspaces": [
    "apps/*",
    "packages/*",
    "tools/*"
  ]
}
```

Choose patterns that match the actual repository structure.

# 🗁 Inspecting Workspaces

Useful commands for inspecting workspace configuration include:

**Display root package information**

```bash
npm pkg get name workspaces
```

**Inspect a workspace package**

```bash
npm pkg get name version --workspace=@my-app/web
```

**List configured workspaces**

```bash
npm query .workspace
```

The npm query command can inspect package metadata using npm's dependency selector syntax.

# 🗁 Workspace Lockfile

Npm workspaces use a root-level lockfile.

Example:

```text
my-monorepo/
├── package.json
├── package-lock.json
├── apps/
│   ├── web/
│   │   └── package.json
│   └── api/
│       └── package.json
└── packages/
    └── shared/
        └── package.json
```

The root `package-lock.json` records the dependency tree for the root project and its workspaces.

Best practices:

* Commit the root lockfile.
* Run dependency installation from the repository root.
* Avoid maintaining conflicting independent lockfiles for packages managed by the same workspace root.
* Use `npm ci` in continuous integration environments.

Install dependencies reproducibly:

```bash
npm ci
```

# 🗁 Workspace Filtering and Selection

The `--workspace` option can select packages by name or path.

Examples:

```bash
npm run test --workspace=apps/web
npm run test --workspace=apps/api
npm run build --workspace=packages/shared
```

Run a command across all workspaces:

```bash
npm run test --workspaces
```

Skip workspaces without a matching script:

```bash
npm run test --workspaces --if-present
```

Run a command in the root package:

```bash
npm run test --workspace-root
```

The root package is not automatically included in `--workspaces` unless requested with `--include-workspace-root`.

# 🗁 Workspace Advantages

| Advantage | Explanation |
|---|---|
| Centralized dependency management | Install and manage dependencies from one root |
| Local package linking | Use related packages without publishing them |
| Shared tooling | Reuse linting, formatting, and build tools |
| Unified lockfile | Maintain a consistent dependency resolution |
| Simplified automation | Run scripts across multiple packages |
| Code reuse | Organize shared libraries separately |
| Easier refactoring | Coordinate changes across related packages |

# 🗁 Workspace Limitations

Workspaces are useful, but they introduce additional architectural considerations.

* A shared lockfile can become large as the repository grows.
* Build order may require additional orchestration.
* Dependency boundaries must be maintained carefully.
* A root-level dependency may unintentionally become available to multiple packages through hoisting.
* Package-specific testing and deployment pipelines may need separate configuration.
* Publishing independent packages requires deliberate versioning and release management.
* Large repositories may benefit from specialized monorepo tooling.

# 🗁 NPM Workspaces vs Separate Repositories

| Feature | NPM Workspaces | Separate repositories |
|---|---|---|
| Repository structure | Multiple packages in one repository | Usually one project per repository |
| Dependency management | Shared root management | Independent management |
| Lockfiles | Root-level lockfile | Separate lockfiles |
| Local package linking | Built in | Requires additional setup |
| Code sharing | Direct workspace dependencies | Registry or Git dependencies |
| Cross-package changes | One repository change set | Multiple repositories |
| CI/CD | Can be centralized or package-specific | Usually configured per repository |

# 🗁 Practical Monorepo Example

Consider a full-stack application:

```text
company-platform/
├── package.json
├── package-lock.json
├── apps/
│   ├── frontend/
│   │   ├── package.json
│   │   └── src/
│   └── backend/
│       ├── package.json
│       └── src/
└── packages/
    └── common/
        ├── package.json
        └── src/
```

Root `package.json`:

```json
{
  "name": "company-platform",
  "private": true,
  "workspaces": [
    "apps/*",
    "packages/*"
  ],
  "scripts": {
    "dev:frontend": "npm run dev --workspace=@company/frontend",
    "dev:backend": "npm run dev --workspace=@company/backend",
    "build": "npm run build --workspaces --if-present",
    "test": "npm run test --workspaces --if-present",
    "lint": "npm run lint --workspaces --if-present"
  }
}
```

Frontend `package.json`:

```json
{
  "name": "@company/frontend",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "test": "node --test",
    "lint": "eslint ."
  },
  "dependencies": {
    "@company/common": "^1.0.0"
  }
}
```

Backend `package.json`:

```json
{
  "name": "@company/backend",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "node --watch src/server.js",
    "build": "node --check src/server.js",
    "test": "node --test",
    "lint": "eslint ."
  },
  "dependencies": {
    "@company/common": "^1.0.0"
  }
}
```

Common package `package.json`:

```json
{
  "name": "@company/common",
  "version": "1.0.0",
  "private": true,
  "main": "index.js",
  "exports": {
    ".": "./index.js"
  }
}
```

Install all dependencies:

```bash
npm install
```

Start the frontend:

```bash
npm run dev:frontend
```

Start the backend:

```bash
npm run dev:backend
```

Build all workspaces:

```bash
npm run build
```

Run tests:

```bash
npm test
```

Run linting:

```bash
npm run lint
```

This architecture keeps application code separate while allowing shared functionality to be developed and maintained within the same repository.

# 🗁 Troubleshooting NPM Workspaces

**Workspace package is not detected**

Check:

* The root `workspaces` property.
* The workspace directory path.
* Whether the workspace contains a valid `package.json`.
* Whether the package name is unique.

Inspect the root configuration:

```bash
npm pkg get workspaces
```

**Workspace dependency cannot be resolved**

Check the dependency name and version:

```bash
npm pkg get dependencies --workspace=@company/frontend
npm pkg get version --workspace=@company/common
```

Install the dependency from the root:

```bash
npm install @company/common --workspace=@company/frontend
```

Ensure the local workspace version satisfies the declared version range.

**Script is missing in a workspace**

Run:

```bash
npm run build --workspace=@company/frontend
```

Inspect the workspace scripts:

```bash
npm pkg get scripts --workspace=@company/frontend
```

If running across all workspaces, use:

```bash
npm run build --workspaces --if-present
```

**Unexpected dependency resolution**

Inspect the dependency tree:

```bash
npm ls --workspaces
```

Check which package depends on a particular dependency:

```bash
npm explain lodash
```

Review the root lockfile and workspace dependency declarations.

**Workspace build fails because a dependency is not built**

Build the dependency first:

```bash
npm run build --workspace=@company/common
npm run build --workspace=@company/frontend
```

For complex dependency graphs, use a build orchestration tool that understands package dependencies.

**Lockfile becomes inconsistent**

From the repository root:

```bash
npm install
```

For a clean, reproducible installation:

```bash
npm ci
```

Do not manually edit the lockfile to resolve ordinary dependency configuration problems.

# 🗁 Best Practices

1. Keep the root package configuration focused on repository-wide concerns.
2. Give every workspace a unique package name.
3. Use clear directory conventions such as `apps/`, `packages/`, and `tools/`.
4. Declare dependencies in the workspace that actually uses them.
5. Keep shared functionality in dedicated packages.
6. Commit the root `package-lock.json`.
7. Run installation and lockfile updates from the repository root.
8. Use `--workspace` for targeted package operations.
9. Use `--workspaces` for repository-wide operations.
10. Keep build and deployment workflows independently manageable.
11. Avoid unnecessary dependencies in the root package.
12. Document package boundaries and dependency relationships.
13. Use `private: true` for packages that should not be published.
14. Use specialized orchestration tools when build dependency ordering becomes complex.

# 🗁 Exercises

1. Create a monorepo with `apps/frontend`, `apps/backend`, and `packages/shared`.
2. Configure the root `workspaces` property.
3. Create a unique `package.json` for each workspace.
4. Install all workspace dependencies using `npm install`.
5. Add a development dependency to only the frontend.
6. Add the shared package as a dependency of the backend.
7. Run the frontend script using `--workspace`.
8. Run tests across all workspaces.
9. Configure a root script that builds all workspaces.
10. Inspect the root lockfile after installing dependencies.
11. Run a command with `--workspaces --if-present`.
12. Experiment with including the root package using `--include-workspace-root`.

# 🗁 Quick Reference

| Command | Description |
|---|---|
| `npm install` | Install dependencies for the root and workspaces |
| `npm install lodash --workspace=web` | Install a dependency in one workspace |
| `npm install --save-dev eslint --workspace=api` | Add a development dependency to a workspace |
| `npm run build --workspace=web` | Run a script in one workspace |
| `npm run build --workspaces` | Run a script across workspaces |
| `npm run test --workspaces --if-present` | Run available test scripts |
| `npm run build --workspaces --include-workspace-root` | Include the root package |
| `npm run build --workspace-root` | Run the root package script |
| `npm ls --workspaces` | Inspect workspace dependencies |
| `npm query .workspace` | Query workspace packages |
| `npm ci` | Perform a clean dependency installation |
| `npm pkg get workspaces` | Inspect workspace configuration |

NPM Workspaces provide a practical foundation for monorepo development. They simplify local package integration and centralized dependency management while preserving individual package boundaries.
