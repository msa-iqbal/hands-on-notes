# npm Commands Reference

A comprehensive reference to **npm (Node Package Manager)**, the default package manager for Node.js. This document covers installation, dependency management, package execution, scripts, configuration, workspaces, security, publishing, and troubleshooting.

# 🗁 Introduction to npm

npm is a package manager used to install, manage, update, and publish JavaScript packages.

Its main components include:

* **npm CLI:** Command-line interface for package management.
* **npm Registry:** Public registry containing JavaScript packages.
* **package.json:** Project metadata, dependencies, and scripts.
* **package-lock.json:** Records the resolved dependency tree.
* **node_modules:** Directory containing installed dependencies.
* **npm cache:** Local cache of downloaded package data.

# 🗁 Installation and Version

Check Node.js version:

```bash
node --version
node -v
```

Check npm version:

```bash
npm --version
npm -v
```

Display npm configuration:

```bash
npm config list
```

Display the npm installation directory:

```bash
npm root -g
```

Display the global executable directory:

```bash
npm bin -g
```

The `npm bin -g` command is not available in some newer npm versions. Inspect the global prefix instead:

```bash
npm prefix -g
```

Display Node.js executable location:

```bash
which node
```

Display npm executable location:

```bash
which npm
```

On Windows:

```powershell
where.exe node
where.exe npm
```

# 🗁 Project Initialization

Create a `package.json` interactively:

```bash
npm init
```

Initialize with default values:

```bash
npm init -y
```

Initialize a project using a package initializer:

```bash
npm create <initializer>
```

Examples:

```bash
npm create vite@latest
npm create next-app@latest
npm create astro@latest
```

Run a package initializer:

```bash
npm init <initializer>
```

Examples:

```bash
npm init react-app my-app
npm init vue@latest my-app
```

# 🗁 Package Installation

Install all dependencies declared in `package.json`:

```bash
npm install
```

Short form:

```bash
npm i
```

Install a package:

```bash
npm install <package>
```

Install a specific version:

```bash
npm install <package>@<version>
```

Install the latest version:

```bash
npm install <package>@latest
```

Install multiple packages:

```bash
npm install <package-a> <package-b>
```

Install a package as a development dependency:

```bash
npm install --save-dev <package>
```

Short form:

```bash
npm install -D <package>
```

Install an optional dependency:

```bash
npm install --save-optional <package>
```

Install a peer dependency:

```bash
npm install --save-peer <package>
```

Install an exact package version:

```bash
npm install --save-exact <package>
```

Install without saving to `package.json`:

```bash
npm install --no-save <package>
```

Install globally:

```bash
npm install --global <package>
```

Short form:

```bash
npm install -g <package>
```

Install a package from a Git repository:

```bash
npm install <git-url>
```

Install a package from a local directory:

```bash
npm install ../my-package
```

Install a package from a tarball:

```bash
npm install ./package.tgz
```

Install a package from a specific registry:

```bash
npm install <package> --registry=<registry-url>
```

# 🗁 Production and Development Dependencies

Install production dependencies:

```bash
npm install --omit=dev
```

Install development dependencies:

```bash
npm install --include=dev
```

Install optional dependencies:

```bash
npm install --include=optional
```

Exclude optional dependencies:

```bash
npm install --omit=optional
```

Install only dependencies required for production:

```bash
npm ci --omit=dev
```

List production dependencies:

```bash
npm ls --omit=dev
```

List development dependencies:

```bash
npm ls --include=dev
```

# 🗁 Package Uninstallation

Remove a package:

```bash
npm uninstall <package>
```

Short form:

```bash
npm un <package>
```

Remove a development dependency:

```bash
npm uninstall <package> --save-dev
```

Remove a global package:

```bash
npm uninstall --global <package>
```

Remove multiple packages:

```bash
npm uninstall <package-a> <package-b>
```

# 🗁 Package Updates

Check outdated dependencies:

```bash
npm outdated
```

Update dependencies within configured version ranges:

```bash
npm update
```

Update a specific package:

```bash
npm update <package>
```

Update global packages:

```bash
npm update --global
```

Update a specific global package:

```bash
npm update --global <package>
```

Install the latest version of a package:

```bash
npm install <package>@latest
```

Update all dependencies beyond their declared version ranges:

```bash
npx npm-check-updates -u
npm install
```

The `npm-check-updates` command requires the corresponding tool to be available through `npx`. Review major version changes before applying them.

# 🗁 Package Information

Display package information:

```bash
npm view <package>
```

Display a specific version:

```bash
npm view <package>@<version>
```

Display the latest version:

```bash
npm view <package> version
```

Display all published versions:

```bash
npm view <package> versions
```

Display package dependencies:

```bash
npm view <package> dependencies
```

Display peer dependencies:

```bash
npm view <package> peerDependencies
```

Display package description:

```bash
npm view <package> description
```

Display package repository:

```bash
npm view <package> repository
```

Search packages:

```bash
npm search <keyword>
```

Display package documentation:

```bash
npm docs <package>
```

Open a package repository:

```bash
npm repo <package>
```

# 🗁 Installed Package Inspection

List installed dependencies:

```bash
npm list
```

Short form:

```bash
npm ls
```

List direct dependencies:

```bash
npm ls --depth=0
```

Display the complete dependency tree:

```bash
npm ls --all
```

List production dependencies:

```bash
npm ls --omit=dev
```

List development dependencies:

```bash
npm ls --include=dev
```

List globally installed packages:

```bash
npm ls --global
```

Display a specific package:

```bash
npm ls <package>
```

Explain why a package is installed:

```bash
npm explain <package>
```

Display dependency information:

```bash
npm explain <package> --json
```

# 🗁 Running Package Scripts

Run a script defined in `package.json`:

```bash
npm run <script>
```

Examples:

```bash
npm run dev
npm run build
npm run test
npm run lint
```

Run the start script:

```bash
npm start
```

Run the test script:

```bash
npm test
```

List available scripts:

```bash
npm run
```

Run a script with arguments:

```bash
npm run <script> -- <arguments>
```

Example:

```bash
npm run build -- --watch
```

Run a script in the background:

```bash
npm run <script> &
```

Run a script without lifecycle hooks:

```bash
npm run <script> --ignore-scripts
```

# 🗁 Package Execution with npx and npm exec

Execute a package binary:

```bash
npx <package>
```

Execute a specific package version:

```bash
npx <package>@<version>
```

Execute a package with arguments:

```bash
npx <package> <arguments>
```

Execute a locally installed binary:

```bash
npx --no-install <command>
```

Use `npm exec`:

```bash
npm exec -- <command>
```

Execute a package through npm:

```bash
npm exec --package=<package> -- <command>
```

Examples:

```bash
npx vite
npx eslint .
npx create-vite my-app
npm exec -- tsc --version
```

`npx` is the npm package execution interface. It can execute locally available binaries or fetch packages when necessary.

# 🗁 Package Version Management

Display the project version:

```bash
npm pkg get version
```

Update the version using semantic versioning:

```bash
npm version patch
npm version minor
npm version major
```

Set a specific version:

```bash
npm version 1.2.3
```

Create a prerelease version:

```bash
npm version prerelease
```

Skip Git tag creation:

```bash
npm version patch --no-git-tag-version
```

Skip Git commit and tag creation:

```bash
npm version patch --no-git-tag-version
```

# 🗁 Package Configuration with npm pkg

Read package properties:

```bash
npm pkg get name
npm pkg get version
npm pkg get scripts
```

Read multiple properties:

```bash
npm pkg get name version description
```

Set package properties:

```bash
npm pkg set name=my-project
npm pkg set version=1.0.0
```

Add scripts:

```bash
npm pkg set scripts.dev="vite"
npm pkg set scripts.build="vite build"
npm pkg set scripts.test="vitest"
```

Set nested properties:

```bash
npm pkg set author.name="Developer Name"
```

Delete a property:

```bash
npm pkg delete description
```

# 🗁 npm Configuration

Display configuration:

```bash
npm config list
```

Display configuration with defaults:

```bash
npm config list --json
```

Get a configuration value:

```bash
npm config get <key>
```

Examples:

```bash
npm config get registry
npm config get prefix
npm config get cache
npm config get save-exact
```

Set configuration:

```bash
npm config set <key> <value>
```

Examples:

```bash
npm config set save-exact true
npm config set registry https://registry.npmjs.org/
npm config set fund false
npm config set audit true
```

Delete configuration:

```bash
npm config delete <key>
```

Edit configuration:

```bash
npm config edit
```

Set configuration for the current project:

```bash
npm config set save-exact true --location=project
```

Set user-level configuration:

```bash
npm config set fund false --location=user
```

# 🗁 npm Configuration Files

npm reads configuration from `.npmrc` files and environment variables.

Common configuration files:

| File | Purpose |
|---|---|
| Project `.npmrc` | Project-specific configuration |
| User `.npmrc` | User-level configuration |
| Global `.npmrc` | Global configuration |
| Built-in configuration | npm installation defaults |

Example project `.npmrc`:

```ini
registry=https://registry.npmjs.org/
save-exact=true
fund=false
audit=true
```

Configure a scoped registry:

```ini
@mycompany:registry=https://registry.example.com/
```

Configure an authentication token through an environment variable:

```ini
//registry.example.com/:_authToken=${NPM_TOKEN}
```

Never commit actual authentication tokens to source control.

# 🗁 npm Cache Management

Display cache directory:

```bash
npm config get cache
```

Verify cache integrity:

```bash
npm cache verify
```

Clean the npm cache:

```bash
npm cache clean --force
```

Inspect cache information:

```bash
npm cache
```

npm's cache is designed to be self-healing. Prefer `npm cache verify` over routinely deleting the cache.

# 🗁 Package Publishing

Check package contents before publishing:

```bash
npm pack --dry-run
```

Create a package archive:

```bash
npm pack
```

Publish a package:

```bash
npm publish
```

Publish a scoped package publicly:

```bash
npm publish --access public
```

Publish with a distribution tag:

```bash
npm publish --tag beta
```

Publish to a specific registry:

```bash
npm publish --registry=<registry-url>
```

Publish a prerelease:

```bash
npm publish --tag next
```

Check published package versions:

```bash
npm view <package> versions
```

# 🗁 Registry Authentication

Log in to npm:

```bash
npm login
```

Log in to a specific registry:

```bash
npm login --registry=<registry-url>
```

Display the authenticated username:

```bash
npm whoami
```

Log out:

```bash
npm logout
```

Check registry connectivity:

```bash
npm ping
```

Display the configured registry:

```bash
npm config get registry
```

# 🗁 npm Workspaces

List configured workspaces:

```bash
npm ls --workspaces
```

Install dependencies across workspaces:

```bash
npm install
```

Run a script in all workspaces:

```bash
npm run build --workspaces
```

Run a script in a specific workspace:

```bash
npm run build --workspace=<workspace>
```

Short form:

```bash
npm run build -w <workspace>
```

Run a script in multiple workspaces:

```bash
npm run test --workspace=packages/api --workspace=packages/web
```

Add a dependency to a workspace:

```bash
npm install <package> --workspace=<workspace>
```

Add a development dependency:

```bash
npm install -D <package> --workspace=<workspace>
```

Remove a dependency from a workspace:

```bash
npm uninstall <package> --workspace=<workspace>
```

Add a dependency to the workspace root:

```bash
npm install <package> --workspace-root
```

# 🗁 Understanding npm Workspaces

Example monorepo structure:

```text
my-monorepo/
├── package.json
├── package-lock.json
├── node_modules/
└── packages/
    ├── web/
    │   └── package.json
    ├── api/
    │   └── package.json
    └── shared/
        └── package.json
```

Example root `package.json`:

```json
{
  "name": "my-monorepo",
  "private": true,
  "workspaces": [
    "packages/*"
  ],
  "scripts": {
    "build": "npm run build --workspaces"
  }
}
```

Install all workspace dependencies:

```bash
npm install
```

Run workspace scripts:

```bash
npm run build --workspaces
```

Run a specific workspace:

```bash
npm run dev --workspace=web
```

# 🗁 Dependency Overrides

Override a transitive dependency version:

```json
{
  "overrides": {
    "some-dependency": "2.5.0"
  }
}
```

Override a dependency nested under another package:

```json
{
  "overrides": {
    "parent-package": {
      "some-dependency": "2.5.0"
    }
  }
}
```

Apply overrides by editing `package.json` and reinstalling:

```bash
npm install
```

Overrides help resolve dependency conflicts and enforce selected versions.

# 🗁 Dependency Auditing and Security

Audit dependencies:

```bash
npm audit
```

Audit production dependencies:

```bash
npm audit --omit=dev
```

Generate JSON audit output:

```bash
npm audit --json
```

Set the minimum severity level:

```bash
npm audit --audit-level=high
```

Attempt automatic vulnerability fixes:

```bash
npm audit fix
```

Attempt fixes including potentially breaking dependency updates:

```bash
npm audit fix --force
```

Inspect outdated dependencies:

```bash
npm outdated
```

Inspect a package's dependency chain:

```bash
npm explain <package>
```

Review changes introduced by `npm audit fix --force` carefully because it may install versions outside declared compatibility ranges.

# 🗁 Clean Installation with npm ci

Install dependencies exactly from the lock file:

```bash
npm ci
```

Install production dependencies:

```bash
npm ci --omit=dev
```

Install without lifecycle scripts:

```bash
npm ci --ignore-scripts
```

Install with a specific registry:

```bash
npm ci --registry=<registry-url>
```

Remove the existing `node_modules` directory and perform a clean installation:

```bash
npm ci
```

`npm ci` is intended for automated and reproducible installations. It requires a compatible lock file and does not update `package.json` or the lock file.

# 🗁 Environment and Runtime Information

Display npm version:

```bash
npm --version
```

Display Node.js version:

```bash
node --version
```

Display npm executable:

```bash
which npm
```

Display Node.js executable:

```bash
which node
```

Display npm root:

```bash
npm root
```

Display global npm root:

```bash
npm root -g
```

Display global prefix:

```bash
npm prefix -g
```

Display cache directory:

```bash
npm config get cache
```

Display current registry:

```bash
npm config get registry
```

Display npm environment information:

```bash
npm config list
```

# 🗁 Useful npm Options

| Option | Description |
|---|---|
| `-g` | Install or manage global packages |
| `-D` | Save as a development dependency |
| `-P` | Save as a production dependency |
| `-O` | Save as an optional dependency |
| `-S` | Save as a regular dependency |
| `--save-exact` | Save exact package versions |
| `--no-save` | Avoid saving dependencies |
| `--save-optional` | Save as an optional dependency |
| `--save-peer` | Save as a peer dependency |
| `--omit=dev` | Exclude development dependencies |
| `--include=dev` | Include development dependencies |
| `--ignore-scripts` | Skip lifecycle scripts |
| `--force` | Override certain npm protections |
| `--dry-run` | Preview an operation |
| `--json` | Produce JSON output where supported |
| `--workspace` | Target a workspace |
| `--workspaces` | Target all configured workspaces |
| `--workspace-root` | Target the workspace root |
| `--registry` | Select a package registry |
| `--audit-level` | Set audit severity threshold |
| `--tag` | Set a package distribution tag |
| `--access` | Set package access level |
| `--location` | Select configuration location |

# 🗁 Common npm Troubleshooting Commands

Check npm installation:

```bash
node --version
npm --version
```

Verify npm cache:

```bash
npm cache verify
```

Check registry connectivity:

```bash
npm ping
```

Check configured registry:

```bash
npm config get registry
```

Inspect installed dependencies:

```bash
npm ls
```

Inspect outdated dependencies:

```bash
npm outdated
```

Inspect a dependency:

```bash
npm explain <package>
```

Check dependency vulnerabilities:

```bash
npm audit
```

Perform a clean installation:

```bash
npm ci
```

# 🗁 Common npm Problems and Solutions

**Problem: `npm: command not found`**

Check Node.js and npm installation:

```bash
node --version
npm --version
```

Verify that the Node.js installation directory is included in `PATH`.

**Problem: Dependency installation fails**

Inspect npm and registry configuration:

```bash
npm config list
npm config get registry
npm ping
```

Retry installation:

```bash
npm install
```

**Problem: Lock file and package manifest are inconsistent**

Review changes to `package.json` and `package-lock.json`.

Regenerate the lock file if appropriate:

```bash
npm install
```

For CI environments:

```bash
npm ci
```

**Problem: Dependency conflicts**

Inspect the dependency tree:

```bash
npm ls
npm explain <package>
```

Review package compatibility and peer dependency requirements.

**Problem: Cache-related errors**

Verify the cache:

```bash
npm cache verify
```

Clean the cache only when necessary:

```bash
npm cache clean --force
```

**Problem: Global package command unavailable**

Inspect the global prefix:

```bash
npm prefix -g
npm root -g
```

Ensure the global executable directory is included in `PATH`.

**Problem: Registry authentication fails**

Check authentication:

```bash
npm whoami
npm config get registry
```

Log in again if necessary:

```bash
npm login
```

# 🗁 npm vs pnpm vs Yarn

| Feature | npm | pnpm | Yarn |
|---|---|---|---|
| Package installation | Yes | Yes | Yes |
| Lock file | `package-lock.json` | `pnpm-lock.yaml` | `yarn.lock` |
| Workspace support | Yes | Yes | Yes |
| Global package management | Yes | Yes | Yes |
| Content-addressable store | Cache | Yes | Depends on version and configuration |
| Package execution | `npx` / `npm exec` | `pnpm dlx` | `yarn dlx` |
| Clean installation | `npm ci` | `pnpm install --frozen-lockfile` | Version-dependent |
| Dependency auditing | `npm audit` | `pnpm audit` | Version-dependent |

# 🗁 Important npm Files and Directories

| File or Directory | Purpose |
|---|---|
| `package.json` | Project metadata, scripts, and dependencies |
| `package-lock.json` | Records the resolved dependency tree |
| `node_modules/` | Installed project dependencies |
| `.npmrc` | npm configuration |
| `npm cache` | Cached package data |
| `npm-shrinkwrap.json` | Publishable dependency lock file |
| Global npm directory | Globally installed packages |

# 🗁 Common npm Workflows

**Create a Node.js project:**

```bash
mkdir my-project
cd my-project
npm init -y
```

**Install dependencies:**

```bash
npm install express
npm install -D nodemon
```

**Configure scripts:**

```bash
npm pkg set scripts.start="node index.js"
npm pkg set scripts.dev="nodemon index.js"
```

**Run the application:**

```bash
npm run dev
```

**Inspect dependencies:**

```bash
npm ls --depth=0
npm outdated
npm explain express
```

**Update dependencies:**

```bash
npm update
```

**Audit dependencies:**

```bash
npm audit
```

**Prepare for production:**

```bash
npm ci --omit=dev
```

**Install dependencies in CI/CD:**

```bash
npm ci
```

# 🗁 Best Practices

* Commit `package.json` and `package-lock.json` to version control.
* Use `npm ci` in CI/CD pipelines.
* Keep Node.js and npm versions consistent across environments.
* Use exact versions when reproducibility requires them.
* Review dependency updates before merging.
* Audit dependencies regularly.
* Avoid unnecessary global package installations.
* Use local project binaries through npm scripts.
* Keep authentication tokens outside source control.
* Use workspaces for monorepo dependency management.
* Avoid mixing npm, Yarn, and pnpm lock files in the same project.
* Review lifecycle scripts from untrusted packages.
* Prefer `npm cache verify` over routinely clearing the cache.
* Use `npm pack --dry-run` before publishing packages.
* Review breaking changes before applying forced dependency updates.

# 🗁 Quick Command Cheat Sheet

| Task | Command |
|---|---|
| Initialize project | `npm init -y` |
| Install dependencies | `npm install` |
| Clean installation | `npm ci` |
| Install production dependencies | `npm ci --omit=dev` |
| Add package | `npm install <package>` |
| Add development dependency | `npm install -D <package>` |
| Add optional dependency | `npm install -O <package>` |
| Install globally | `npm install -g <package>` |
| Remove package | `npm uninstall <package>` |
| Update dependencies | `npm update` |
| Check outdated packages | `npm outdated` |
| List dependencies | `npm ls` |
| List direct dependencies | `npm ls --depth=0` |
| Explain dependency | `npm explain <package>` |
| Run script | `npm run <script>` |
| Run start script | `npm start` |
| Run tests | `npm test` |
| Execute package | `npx <package>` |
| Execute local binary | `npm exec -- <command>` |
| View package information | `npm view <package>` |
| Search packages | `npm search <keyword>` |
| Read package version | `npm pkg get version` |
| Set package version | `npm version patch` |
| Audit dependencies | `npm audit` |
| Fix vulnerabilities | `npm audit fix` |
| Check registry | `npm ping` |
| Display configuration | `npm config list` |
| Get registry | `npm config get registry` |
| Verify cache | `npm cache verify` |
| Clean cache | `npm cache clean --force` |
| Publish package | `npm publish` |
| Create package archive | `npm pack` |
| Run workspace script | `npm run build --workspace=<workspace>` |
| Run all workspace scripts | `npm run build --workspaces` |
| Display npm version | `npm --version` |

# 🗁 Important Notes

* npm is distributed with Node.js.
* `npm install` resolves and installs dependencies using the package manifest and lock file.
* `npm ci` performs a clean, lock-file-based installation.
* `npx` can execute locally installed or remotely fetched package binaries.
* `npm exec` provides package execution through npm.
* `npm audit` identifies known security vulnerabilities in dependencies.
* npm workspaces support monorepo development.
* `package-lock.json` should be committed for reproducible installations.
* Avoid committing registry authentication tokens.
* npm command behavior can vary between major versions.

# 🗁 Official Documentation

* [npm Official Documentation](https://docs.npmjs.com/)
* [npm CLI Commands](https://docs.npmjs.com/cli/)
* [npm Install](https://docs.npmjs.com/cli/v11/commands/npm-install)
* [npm CI](https://docs.npmjs.com/cli/v11/commands/npm-ci)
* [npm Run](https://docs.npmjs.com/cli/v11/commands/npm-run)
* [npm Exec](https://docs.npmjs.com/cli/v11/commands/npm-exec)
* [npm Workspaces](https://docs.npmjs.com/cli/v11/using-npm/workspaces)
* [npm Configuration](https://docs.npmjs.com/cli/v11/using-npm/config)
* [npm Audit](https://docs.npmjs.com/cli/v11/commands/npm-audit)
* [npm Publishing](https://docs.npmjs.com/cli/v11/commands/npm-publish)
* [npm GitHub Repository](https://github.com/npm/cli)
