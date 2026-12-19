# npm Commands

npm (Node Package Manager) provides a command-line interface for managing JavaScript and Node.js projects. It handles package installation, dependency management, script execution, package publishing, security auditing, configuration, and workspace operations.

This document serves as a practical reference for commonly used npm commands.

# 🗁 Checking Node.js and npm Versions

Check the installed versions:

```bash
node --version
npm --version
```

Display detailed npm environment information:

```bash
npm version
```

Check the location of the Node.js executable:

```bash
which node
which npm
```

On Windows:

```powershell
where.exe node
where.exe npm
```

# 🗁 Getting Help

Display general npm help:

```bash
npm help
```

Open help for a specific command:

```bash
npm help install
npm help publish
npm help config
```

Use command-specific help:

```bash
npm install --help
npm run --help
npm audit --help
```

# 🗁 Project Initialization Commands

Create a new package interactively:

```bash
npm init
```

Create a package with default values:

```bash
npm init -y
```

Read package metadata:

```bash
npm pkg get name
npm pkg get version
npm pkg get scripts
```

Read multiple properties:

```bash
npm pkg get name version description
```

Update package metadata:

```bash
npm pkg set name="my-project"
npm pkg set version="1.0.0"
npm pkg set description="A Node.js application"
```

Add a script:

```bash
npm pkg set scripts.dev="node --watch src/index.js"
npm pkg set scripts.start="node src/index.js"
```

Delete a package property:

```bash
npm pkg delete description
```

# 🗁 Package Installation Commands

Install all dependencies listed in `package.json`:

```bash
npm install
```

Short alias:

```bash
npm i
```

Install a package:

```bash
npm install express
```

Install a development dependency:

```bash
npm install --save-dev typescript
```

Short form:

```bash
npm install -D typescript
```

Install a package globally:

```bash
npm install --global typescript
```

Short form:

```bash
npm install -g typescript
```

Install an exact version:

```bash
npm install express@4.21.2 --save-exact
```

Install without saving the dependency to `package.json`:

```bash
npm install lodash --no-save
```

Update only the package lockfile:

```bash
npm install --package-lock-only
```

Install dependencies while omitting development dependencies:

```bash
npm install --omit=dev
```

# 🗁 Clean Installation

Install dependencies exactly as recorded in the lockfile:

```bash
npm ci
```

Important characteristics:

* Requires a supported lockfile such as `package-lock.json`.
* Removes the existing `node_modules` directory before installation.
* Does not update `package.json` or the lockfile.
* Fails when the lockfile and package metadata are inconsistent.
* Is suitable for reproducible CI/CD installations.

Use the same dependency-shaping options used when generating the lockfile. If those options are stored in project configuration, `npm ci` can apply them automatically.

# 🗁 Package Removal Commands

Remove a package:

```bash
npm uninstall express
```

Short alias:

```bash
npm un express
```

Remove a development dependency:

```bash
npm uninstall --save-dev typescript
```

Remove a globally installed package:

```bash
npm uninstall --global typescript
```

# 🗁 Package Update Commands

Check outdated packages:

```bash
npm outdated
```

Update dependencies within the version ranges specified in `package.json`:

```bash
npm update
```

Update one package:

```bash
npm update express
```

Inspect package metadata:

```bash
npm view express
```

Inspect a particular version:

```bash
npm view express@4.21.2
```

Check available versions:

```bash
npm view express versions
```

Display the installed dependency tree:

```bash
npm ls
```

Display only top-level dependencies:

```bash
npm ls --depth=0
```

Inspect why a package is installed:

```bash
npm explain lodash
```

# 🗁 Dependency Maintenance Commands

Rebuild installed packages:

```bash
npm rebuild
```

Rebuild a specific package:

```bash
npm rebuild sharp
```

Rebuild runs applicable package lifecycle scripts, including native-module build steps.

Deduplicate dependencies:

```bash
npm dedupe
```

This attempts to simplify the dependency tree by moving compatible shared dependencies higher in the tree. It may also modify the lockfile.

Remove extraneous packages:

```bash
npm prune
```

Remove development dependencies:

```bash
npm prune --omit=dev
```

# 🗁 Script Execution Commands

List available scripts:

```bash
npm run
```

Execute a custom script:

```bash
npm run dev
npm run build
npm run lint
```

Run the `start` script:

```bash
npm start
```

Run the `test` script:

```bash
npm test
```

Pass additional arguments to a script:

```bash
npm run test -- --watch
npm run build -- --verbose
```

The `--` separator tells npm to pass subsequent arguments to the script command.

# 🗁 Executing Package Binaries

Execute a locally installed package binary:

```bash
npm exec -- eslint .
```

Execute a package without manually installing it first:

```bash
npm exec --yes --package=cowsay -- cowsay "Hello npm"
```

The `npx` interface provides a related way to execute package binaries:

```bash
npx eslint .
npx prettier --write .
```

For repeatable project workflows, prefer installing tools as project dependencies and invoking them through npm scripts.

# 🗁 Package Publishing Commands

Create a package archive:

```bash
npm pack
```

Preview the archive contents before publishing:

```bash
npm pack --dry-run
```

Publish a package:

```bash
npm publish
```

Publish under a tag:

```bash
npm publish --tag beta
```

Publish a scoped package publicly:

```bash
npm publish --access public
```

Change the package version:

```bash
npm version patch
npm version minor
npm version major
```

Other version options:

```bash
npm version 2.0.0
npm version prerelease
```

Version commands can update `package.json` and the lockfile and may create a Git commit and tag, depending on configuration.

Manage distribution tags:

```bash
npm dist-tag ls
npm dist-tag add my-package@2.0.0 beta
npm dist-tag add my-package@2.0.0 latest
npm dist-tag rm my-package beta
```

Deprecate a published package version:

```bash
npm deprecate my-package@1.0.0 "Please upgrade to version 2."
```

Unpublish a package version:

```bash
npm unpublish my-package@1.0.0
```

Unpublishing is restricted by registry policies, package age, usage, and other conditions. It is not a general-purpose way to remove arbitrary published versions. Deprecation is often a better approach.

# 🗁 Security Commands

Check dependencies for known vulnerabilities:

```bash
npm audit
```

Attempt compatible vulnerability fixes:

```bash
npm audit fix
```

Review the audit report in JSON format:

```bash
npm audit --json
```

Review registry signatures and provenance attestations where supported:

```bash
npm audit signatures
```

Support depends on the npm version, registry, and package metadata.

Display package funding information:

```bash
npm fund
```

Do not use `npm audit fix --force` automatically. It may install versions outside declared compatibility ranges and introduce breaking changes.

# 🗁 Cache Management Commands

Verify the npm cache:

```bash
npm cache verify
```

Display cache information:

```bash
npm config get cache
```

Clear the cache:

```bash
npm cache clean --force
```

npm's cache is integrity-checked and normally handles corrupted entries itself. Routine cache clearing is unnecessary; use it only when troubleshooting a specific cache-related problem.

# 🗁 Configuration Commands

Display all npm configuration:

```bash
npm config list
```

Display configuration with source details:

```bash
npm config list --json
```

Read a configuration value:

```bash
npm config get registry
npm config get prefix
npm config get cache
```

Set a configuration value:

```bash
npm config set fund false
npm config set audit true
```

Set a registry:

```bash
npm config set registry https://registry.npmjs.org/
```

Delete a configuration value:

```bash
npm config delete fund
```

Open the user configuration file:

```bash
npm config edit
```

Project-level configuration can be stored in `.npmrc`:

```ini
registry=https://registry.npmjs.org/
save-exact=true
fund=false
```

Avoid committing authentication tokens or other secrets in `.npmrc`.

# 🗁 Configuration Precedence

npm configuration can come from several sources. In general, command-line options override environment variables, which override project, user, and global configuration, followed by built-in defaults.

```mermaid
flowchart TD
    A["Command-line options"] --> B["Environment variables"]
    B --> C["Project .npmrc"]
    C --> D["User .npmrc"]
    D --> E["Global .npmrc"]
    E --> F["Built-in defaults"]
```

The effective value depends on the configuration source and the option being evaluated.

# 🗁 Directory and Prefix Commands

Display the local project prefix:

```bash
npm prefix
```

Display the global installation prefix:

```bash
npm prefix -g
```

Display the local package installation directory:

```bash
npm root
```

Display the global package installation directory:

```bash
npm root -g
```

Local executable binaries are generally available in:

```text
node_modules/.bin/
```

Use npm scripts or `npm exec` to run local binaries.

The old `npm bin` command is deprecated or unavailable in modern npm versions. Do not rely on it in new workflows.

# 🗁 Registry Commands

Check the configured registry:

```bash
npm config get registry
```

Test registry connectivity:

```bash
npm ping
```

Authenticate with a registry:

```bash
npm login
```

Display the authenticated username:

```bash
npm whoami
```

Log out:

```bash
npm logout
```

Search the registry:

```bash
npm search express
npm search typescript
```

Inspect package information:

```bash
npm view react
npm view react@latest version
npm view react dependencies
npm view react dist-tags
```

# 🗁 Workspace Commands

Run a script in one workspace:

```bash
npm run build --workspace=apps/api
```

Run a command in multiple workspaces:

```bash
npm run test --workspaces
```

Install a dependency into a specific workspace:

```bash
npm install express --workspace=apps/api
```

Install a development dependency into a workspace:

```bash
npm install -D typescript --workspace=apps/api
```

Run a script in all workspaces, including the root project:

```bash
npm run lint --workspaces --include-workspace-root
```

Run a command from the root workspace only:

```bash
npm run build --workspace=.
```

Workspace commands are especially useful in monorepos containing multiple related packages.

# 🗁 Common npm Flags

| Flag | Purpose |
|---|---|
| `--save` | Save a dependency to `dependencies`; this is the default for modern `npm install` |
| `--save-dev` | Save a dependency to `devDependencies` |
| `--global` | Install or operate globally |
| `--force` | Override certain protections and checks |
| `--yes` | Automatically answer yes to supported prompts |
| `--dry-run` | Preview an operation without applying its normal changes |
| `--json` | Output machine-readable JSON where supported |
| `--verbose` | Display more detailed logs |
| `--silent` | Reduce output |
| `--offline` | Prevent network requests and use available local data |
| `--prefer-offline` | Prefer cached data while allowing network access |
| `--ignore-scripts` | Skip package lifecycle scripts |
| `--omit=dev` | Omit development dependencies from installation |
| `--no-audit` | Skip automatic security auditing for the operation |
| `--no-fund` | Suppress funding notices |
| `--save-exact` | Save exact dependency versions |

Use flags carefully:

* `--force` can bypass safeguards and should not be a routine troubleshooting option.
* `--ignore-scripts` can prevent required package setup or native builds.
* `--offline` may fail if required package data is not cached.
* `--omit=dev` is useful for production installations but can exclude tools needed during builds.
* `--dry-run` previews supported operations; it does not guarantee that every external side effect is simulated.

# 🗁 Practical Workflow

### 🖆 Practical Workflow: Starting a Project

```bash
mkdir my-node-app
cd my-node-app

npm init -y

npm install express
npm install -D nodemon

mkdir src
```

Add scripts:

```bash
npm pkg set scripts.start="node src/index.js"
npm pkg set scripts.dev="nodemon src/index.js"
```

Example project structure:

```text
my-node-app/
├── node_modules/
├── src/
│   └── index.js
├── package.json
└── package-lock.json
```

Run the development server:

```bash
npm run dev
```

Run the application:

```bash
npm start
```

### 🖆 Practical Workflow: CI/CD Installation

Use a committed lockfile to install reproducible dependencies:

```bash
npm ci
npm run build
npm test
```

Production-only installation:

```bash
npm ci --omit=dev
```

Typical CI/CD workflow:

```mermaid
flowchart TD
    A["Checkout repository"] --> B["Install Node.js"]
    B --> C["Run npm ci"]
    C --> D["Run lint and tests"]
    D --> E["Build application"]
    E --> F["Deploy application"]
```

### 🖆 Practical Workflow: Updating Dependencies

Inspect outdated dependencies:

```bash
npm outdated
```

Review package metadata:

```bash
npm view express version
```

Update dependencies within their declared ranges:

```bash
npm update
```

Review the changes:

```bash
npm ls --depth=0
```

Run tests:

```bash
npm test
npm run build
```

Review and commit the updated lockfile after validating the changes.

### 🖆 Practical Workflow: Security Review

Run an audit:

```bash
npm audit
```

Review vulnerabilities and their dependency paths:

```bash
npm explain vulnerable-package
```

Attempt compatible fixes:

```bash
npm audit fix
```

Verify the project:

```bash
npm ls
npm test
npm run build
```

Review the resulting dependency and lockfile changes before committing.

### 🖆 Practical Workflow: Publishing a Package

Check package metadata:

```bash
npm pkg get name version
```

Inspect files included in the package:

```bash
npm pack --dry-run
```

Verify authentication:

```bash
npm whoami
```

Update the version:

```bash
npm version patch
```

Publish:

```bash
npm publish
```

For a scoped package intended to be public:

```bash
npm publish --access public
```

# 🗁 Useful Command Comparison

| Task | Command |
|---|---|
| Install dependencies | `npm install` |
| Clean dependency installation | `npm ci` |
| Add a package | `npm install package` |
| Add development dependency | `npm install -D package` |
| Remove a package | `npm uninstall package` |
| Check outdated packages | `npm outdated` |
| Update compatible dependencies | `npm update` |
| List installed packages | `npm ls` |
| Inspect dependency origin | `npm explain package` |
| Run a script | `npm run script` |
| Execute a package binary | `npm exec -- command` |
| Create package archive | `npm pack` |
| Publish a package | `npm publish` |
| Audit vulnerabilities | `npm audit` |
| Verify cache | `npm cache verify` |
| Check registry | `npm ping` |
| Read configuration | `npm config list` |

# 🗁 Common Mistakes

**Using `npm install` instead of `npm ci` in CI**

`npm install` may update the lockfile. Prefer `npm ci` when the objective is to install the exact dependency tree represented by the committed lockfile.

**Deleting the lockfile unnecessarily**

Deleting `package-lock.json` can cause dependency versions to be resolved again. Keep the lockfile under version control for application projects.

**Using `--force` to fix every installation problem**

Investigate dependency conflicts and compatibility first. Forced installation can introduce breaking changes.

**Installing development tools globally**

Global tools can produce version differences between developer machines and CI environments. Prefer project-local development dependencies when practical.

**Running `npm audit fix` without reviewing changes**

Security fixes can change installed dependency versions. Review the lockfile and run tests after applying them.

**Confusing `npm update` with changing version ranges**

`npm update` generally respects the ranges in `package.json`. It does not automatically rewrite those ranges to newer major versions.

**Using `npm bin` in modern scripts**

Use `npm exec`, npm scripts, or the `node_modules/.bin` directory instead.

**Clearing the cache routinely**

The npm cache is designed to verify cached content. Use `npm cache verify` before considering a forced cache cleanup.

# 🗁 Troubleshooting

**npm command not found**

Check the Node.js and npm installations:

```bash
node --version
npm --version
```

Verify that the npm executable is available in the system `PATH`.

**Permission denied during global installation**

Inspect the global prefix:

```bash
npm prefix -g
npm root -g
```

Use a properly configured Node.js version manager or a user-owned global installation directory instead of routinely running npm with elevated privileges.

**Registry connection failure**

Check the registry:

```bash
npm config get registry
npm ping
```

Inspect proxy and network configuration:

```bash
npm config list
```

**Dependency installation conflict**

Inspect the dependency tree:

```bash
npm ls
npm explain package-name
```

Review peer dependency requirements and compatible package versions before changing installation flags.

**Lockfile mismatch**

If the project lockfile is outdated relative to `package.json`, update it intentionally:

```bash
npm install
```

Review the resulting lockfile changes and commit them before running `npm ci` in CI.

**Corrupted or inconsistent cache**

Verify the cache:

```bash
npm cache verify
```

Only if a specific cache problem persists, consider:

```bash
npm cache clean --force
```

**A package binary cannot be found**

Check whether the package is installed:

```bash
npm ls package-name
```

Inspect the local executable directory:

```bash
ls node_modules/.bin/
```

Run the binary through an npm script or `npm exec`.

# 🗁 Best Practices

* Use a supported Node.js LTS release.
* Keep npm and Node.js versions consistent across development and CI environments.
* Commit `package-lock.json` for application projects.
* Prefer `npm ci` for clean CI/CD installations.
* Use local development dependencies for project tooling.
* Review dependency changes before committing.
* Avoid unnecessary global package installations.
* Use `npm audit` as part of dependency maintenance.
* Protect registry credentials and authentication tokens.
* Avoid routine use of `--force`.
* Preview package contents with `npm pack --dry-run` before publishing.
* Use npm workspaces to manage related packages in monorepos.
* Prefer npm scripts for repeatable project commands.

# 🗁 Practice Exercises

1. Check the installed Node.js and npm versions.
2. Create a project using `npm init -y`.
3. Install Express as a production dependency.
4. Install TypeScript as a development dependency.
5. Add `dev`, `build`, and `test` scripts to `package.json`.
6. List all installed top-level dependencies.
7. Find out why a particular transitive dependency is installed.
8. Check outdated packages and update compatible dependencies.
9. Run a security audit and review the results.
10. Verify the npm cache.
11. Generate a package archive using `npm pack`.
12. Practice a clean installation using `npm ci`.

# 🗁 Quick Reference

```bash
# Versions and help
node --version
npm --version
npm help
npm install --help

# Project initialization
npm init
npm init -y

# Package management
npm install
npm install express
npm install -D typescript
npm uninstall express
npm update
npm outdated

# Dependency inspection
npm ls --depth=0
npm explain lodash
npm dedupe
npm prune
npm rebuild

# Scripts and execution
npm run
npm run dev
npm start
npm test
npm exec -- eslint .

# Clean installation
npm ci

# Security
npm audit
npm audit fix
npm fund

# Cache
npm cache verify

# Configuration
npm config list
npm config get registry
npm config set fund false

# Registry
npm ping
npm login
npm whoami
npm logout
npm search express
npm view express

# Publishing
npm pack --dry-run
npm version patch
npm publish
```

# 🗁 Conclusion

The npm CLI provides a comprehensive toolset for managing the entire lifecycle of a JavaScript project, from initialization and dependency installation to testing, security auditing, and publishing.

Understanding the differences between commands such as `npm install`, `npm ci`, `npm update`, `npm exec`, and `npm publish` helps maintain predictable, secure, and reproducible development workflows.
