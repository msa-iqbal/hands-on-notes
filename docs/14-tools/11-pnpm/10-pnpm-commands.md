# pnpm Commands

pnpm provides a comprehensive command-line interface (CLI) for managing JavaScript and TypeScript projects.

It supports dependency installation, package management, workspace operations, script execution, package publishing, security auditing, and project maintenance.

This document serves as a practical reference for commonly used pnpm commands, their options, and real-world usage.

# 🗁 Checking pnpm Information

Check the installed pnpm version:

```bash
pnpm --version
```

Display general help:

```bash
pnpm --help
```

Display help for a specific command:

```bash
pnpm install --help
```

Check the Node.js version:

```bash
node --version
```

Check the npm version:

```bash
npm --version
```

Check the configured registry:

```bash
pnpm config get registry
```

# 🗁 Installing Dependencies

Install all project dependencies:

```bash
pnpm install
```

Short form:

```bash
pnpm i
```

Install dependencies without modifying the lockfile:

```bash
pnpm install --frozen-lockfile
```

Install production dependencies only:

```bash
pnpm install --prod
```

Install without running dependency lifecycle scripts:

```bash
pnpm install --ignore-scripts
```

Install dependencies without displaying progress:

```bash
pnpm install --silent
```

Install dependencies while ignoring the lockfile:

```bash
pnpm install --no-frozen-lockfile
```

Use the last option only when intentionally allowing pnpm to update the lockfile.

# 🗁 Adding Packages

Add a production dependency:

```bash
pnpm add express
```

Add a development dependency:

```bash
pnpm add -D typescript
```

Add an optional dependency:

```bash
pnpm add -O package-name
```

Add a peer dependency:

```bash
pnpm add --save-peer package-name
```

Install a specific version:

```bash
pnpm add express@5.0.0
```

Install the latest version:

```bash
pnpm add express@latest
```

Install a package globally:

```bash
pnpm add -g pnpm
```

Global package installation may require a configured global binary directory.

# 🗁 Removing Packages

Remove a dependency:

```bash
pnpm remove express
```

Short form:

```bash
pnpm rm express
```

Remove a development dependency:

```bash
pnpm remove -D typescript
```

Remove a package from a workspace package:

```bash
pnpm --filter web remove express
```

# 🗁 Updating Packages

Check outdated dependencies:

```bash
pnpm outdated
```

Update dependencies within their declared version ranges:

```bash
pnpm update
```

Update one dependency:

```bash
pnpm update express
```

Update to a specific version:

```bash
pnpm update express@5.0.0
```

Update dependencies to their latest versions:

```bash
pnpm update --latest
```

Update only development dependencies:

```bash
pnpm update --dev
```

Update only production dependencies:

```bash
pnpm update --prod
```

Review dependency changes after updating:

```bash
git diff -- package.json pnpm-lock.yaml
```

# 🗁 Running Package Scripts

Run a script defined in `package.json`:

```bash
pnpm run dev
```

Short form:

```bash
pnpm dev
```

Run a build script:

```bash
pnpm build
```

Run tests:

```bash
pnpm test
```

List available scripts:

```bash
pnpm run
```

Pass arguments to a script:

```bash
pnpm run test -- --watch
```

Execute a locally installed binary:

```bash
pnpm exec eslint .
```

Run a package without permanently adding it to the project:

```bash
pnpm dlx create-vite my-app
```

# 🗁 Listing Dependencies

List direct dependencies:

```bash
pnpm list --depth 0
```

List the complete dependency tree:

```bash
pnpm list --depth Infinity
```

List production dependencies:

```bash
pnpm list --prod
```

List development dependencies:

```bash
pnpm list --dev
```

List dependencies for a specific workspace package:

```bash
pnpm --filter web list --depth 0
```

Check why a package is installed:

```bash
pnpm why lodash
```

Find dependency information recursively:

```bash
pnpm why lodash --recursive
```

# 🗁 Dependency Auditing

Check dependencies for known vulnerabilities:

```bash
pnpm audit
```

Audit production dependencies:

```bash
pnpm audit --prod
```

Set a minimum vulnerability severity when supported:

```bash
pnpm audit --audit-level high
```

Attempt automatic vulnerability remediation:

```bash
pnpm audit --fix
```

Review the resulting dependency and lockfile changes before committing them.

# 🗁 Workspace Commands

List workspace packages:

```bash
pnpm -r list --depth -1
```

Run a script recursively across workspace packages:

```bash
pnpm -r run build
```

Run tests recursively:

```bash
pnpm -r run test
```

Run a command in a specific package:

```bash
pnpm --filter web run dev
```

Run a command in a package and its dependencies:

```bash
pnpm --filter web... run build
```

Run a command in a package and its dependents:

```bash
pnpm --filter ...shared run test
```

Run a command in every package that matches a pattern:

```bash
pnpm --filter "./packages/*" run build
```

Run commands in parallel where appropriate:

```bash
pnpm -r --parallel run dev
```

Execute recursive commands in topological order by default when the dependency graph allows it. Use `--parallel` when execution order is not required.

# 🗁 Workspace Package Management

Add a local workspace dependency:

```bash
pnpm --filter web add @company/shared@workspace:*
```

Add a dependency to the root workspace package:

```bash
pnpm add -Dw typescript
```

Run a script in the root workspace package:

```bash
pnpm -w run build
```

Install dependencies across the workspace:

```bash
pnpm install
```

Update dependencies across the workspace:

```bash
pnpm -r update
```

# 🗁 Store Management

Display the pnpm store path:

```bash
pnpm store path
```

Inspect the store status:

```bash
pnpm store status
```

Prune unreferenced packages from the store:

```bash
pnpm store prune
```

The store is shared across projects when they use the same configured store location. Pruning removes packages that are no longer referenced by projects known to pnpm.

# 🗁 Configuration Commands

Display pnpm configuration:

```bash
pnpm config list
```

Get a configuration value:

```bash
pnpm config get registry
```

Set a configuration value:

```bash
pnpm config set registry https://registry.npmjs.org/
```

Delete a configuration value:

```bash
pnpm config delete registry
```

Configuration can be stored at different levels, including project, user, and global configuration files.

Inspect `.npmrc` files when a setting behaves differently from what you expect.

# 🗁 Cache and Lockfile Operations

Regenerate dependency resolution information:

```bash
pnpm install --no-frozen-lockfile
```

Reinstall dependencies:

```bash
rm -rf node_modules
pnpm install
```

Verify the lockfile and dependency manifest:

```bash
pnpm install --frozen-lockfile
```

Clear the package store's unused entries:

```bash
pnpm store prune
```

Do not delete `pnpm-lock.yaml` merely to resolve an installation error. First investigate the mismatch and preserve reproducible dependency versions.

# 🗁 Package Publishing Commands

Create a package archive:

```bash
pnpm pack
```

Publish a package:

```bash
pnpm publish
```

Publish a package with public access:

```bash
pnpm publish --access public
```

Publish a prerelease version:

```bash
pnpm publish --tag beta
```

Preview package contents before publishing:

```bash
pnpm pack --dry-run
```

Use the appropriate registry, access settings, and publishing credentials for the package.

# 🗁 Useful Command-Line Options

| Option | Purpose |
|---|---|
| `-D` | Add a development dependency. |
| `-O` | Add an optional dependency. |
| `-g` | Perform a global operation where supported. |
| `-w` | Target the workspace root. |
| `-r` | Run a command recursively. |
| `--filter` | Select workspace packages. |
| `--prod` | Target production dependencies. |
| `--dev` | Target development dependencies. |
| `--latest` | Update dependencies to latest versions. |
| `--frozen-lockfile` | Prevent lockfile modifications during installation. |
| `--ignore-scripts` | Skip lifecycle scripts. |
| `--silent` | Reduce command output. |
| `--offline` | Use locally available package data where possible. |
| `--recursive` | Execute a command recursively. |
| `--parallel` | Run recursive tasks in parallel. |

Available options depend on the command and installed pnpm version. Check command-specific help when necessary.

# 🗁 Common Development Workflows

Create a new Vite project:

```bash
pnpm create vite my-app
cd my-app
pnpm install
pnpm dev
```

Install and configure TypeScript:

```bash
pnpm add -D typescript
pnpm exec tsc --init
```

Install ESLint:

```bash
pnpm add -D eslint
pnpm exec eslint --init
```

Run project checks:

```bash
pnpm lint
pnpm test
pnpm build
```

Install a project from a cloned repository:

```bash
git clone https://github.com/example/project.git
cd project
pnpm install --frozen-lockfile
```

# 🗁 Command Execution Flow

```mermaid
flowchart TD
    A["Developer"] --> B["pnpm CLI"]
    B --> C{"Command Type"}
    C -->|Install| D["Dependency Resolution"]
    C -->|Add or Remove| E["Manifest Update"]
    C -->|Script| F["Script Execution"]
    C -->|Workspace| G["Package Selection"]
    C -->|Audit| H["Security Advisory Check"]
    C -->|Publish| I["Package Distribution"]
    D --> J["pnpm Store and Virtual Store"]
    E --> K["Update Lockfile"]
    F --> L["Run Project Tool"]
    G --> M["Execute Workspace Tasks"]
```

# 🗁 Troubleshooting Common Commands

**Command not found**

Check the pnpm installation:

```bash
pnpm --version
```

If pnpm is unavailable, configure it using Corepack or the official installation method.

**Package installation fails**

Check registry configuration:

```bash
pnpm config get registry
```

Verify network connectivity, registry access, and authentication.

**Lockfile is out of date**

Run an intentional installation:

```bash
pnpm install
```

Review and commit the updated lockfile.

**Workspace package is not found**

Check the workspace configuration:

```bash
cat pnpm-workspace.yaml
```

Verify that the package directory matches one of the configured workspace patterns.

**Script is not recognized**

List available scripts:

```bash
pnpm run
```

Check the current directory and the `scripts` section of `package.json`.

**Global command is unavailable**

Check the global binary directory:

```bash
pnpm bin -g
```

If supported by the installed pnpm version, configure the global directory and ensure it is included in your system's `PATH`.

# 🗁 Best Practices

* Use `pnpm install --frozen-lockfile` in CI.
* Commit `pnpm-lock.yaml`.
* Pin the package manager version.
* Prefer targeted dependency updates.
* Review dependency changes before committing.
* Use `pnpm why` to investigate unexpected packages.
* Run `pnpm audit` regularly.
* Use workspace filters to target specific packages.
* Avoid unnecessary global installations.
* Use `pnpm exec` for project-local command-line tools.
* Inspect package contents before publishing.
* Consult command-specific help for version-dependent options.

# 🗁 Practical Exercises

1. Display the installed pnpm version and general help.
2. Create a project and install its dependencies.
3. Add Express as a production dependency.
4. Add TypeScript as a development dependency.
5. Remove a dependency from the project.
6. List direct and transitive dependencies.
7. Find why a specific package is installed.
8. Check outdated dependencies and update one package.
9. Run a project script with additional arguments.
10. Execute ESLint through `pnpm exec`.
11. Run a command in a specific workspace package.
12. Inspect the pnpm store path and prune unused entries.
13. Run a dependency audit.
14. Create a package archive and inspect its contents.

# 🗁 Quick Reference

| Task | Command |
|---|---|
| Version | `pnpm --version` |
| Help | `pnpm --help` |
| Install | `pnpm install` |
| Frozen install | `pnpm install --frozen-lockfile` |
| Add package | `pnpm add package` |
| Add dev package | `pnpm add -D package` |
| Remove package | `pnpm remove package` |
| Update packages | `pnpm update` |
| Check outdated | `pnpm outdated` |
| List dependencies | `pnpm list` |
| Explain dependency | `pnpm why package` |
| Run script | `pnpm run script` |
| Execute binary | `pnpm exec command` |
| Run temporary package | `pnpm dlx package` |
| Workspace command | `pnpm --filter package run script` |
| Recursive command | `pnpm -r run script` |
| Audit | `pnpm audit` |
| Store path | `pnpm store path` |
| Store cleanup | `pnpm store prune` |
| Configuration | `pnpm config list` |
| Pack package | `pnpm pack` |
| Publish package | `pnpm publish` |

# 🗁 Conclusion

The pnpm CLI provides the essential tools for managing modern JavaScript projects, from installing dependencies to publishing packages and maintaining monorepos.

Understanding these commands makes development workflows more efficient, predictable, and maintainable. Use the appropriate command for each task, review changes before committing, and keep your package manager and dependencies consistently maintained.
