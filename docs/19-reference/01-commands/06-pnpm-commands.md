# pnpm Commands Reference

A comprehensive reference to **pnpm (Performant npm)**, a fast, disk-efficient package manager for JavaScript and Node.js projects.

pnpm manages project dependencies, package installations, scripts, workspaces, package publishing, and monorepo development. It uses a content-addressable store and links packages into project dependency directories to reduce duplicated storage.

# 🗁 Introduction to pnpm

Check the installed pnpm version:

```bash
pnpm --version
```

Display pnpm help:

```bash
pnpm help
```

Display help for a specific command:

```bash
pnpm help install
pnpm help add
pnpm help update
```

Display the Node.js version:

```bash
node --version
```

Display the npm version:

```bash
npm --version
```

Install pnpm using Corepack where supported by the installed Node.js distribution:

```bash
corepack enable
corepack prepare pnpm@latest --activate
```

Install pnpm using npm:

```bash
npm install --global pnpm
```

Install a specific pnpm version:

```bash
npm install --global pnpm@10
```

Update pnpm:

```bash
pnpm self-update
```

The availability of `self-update` depends on how pnpm was installed. Corepack-managed installations should be updated through Corepack.

# 🗁 Package Installation

Install dependencies defined in `package.json`:

```bash
pnpm install
```

Short form:

```bash
pnpm i
```

Install dependencies using the lockfile without modifying it:

```bash
pnpm install --frozen-lockfile
```

Install dependencies and allow lockfile updates:

```bash
pnpm install --no-frozen-lockfile
```

Install production dependencies only:

```bash
pnpm install --prod
```

Install development dependencies as well:

```bash
pnpm install --dev
```

Install dependencies while ignoring lifecycle scripts:

```bash
pnpm install --ignore-scripts
```

Install dependencies without running an interactive prompt:

```bash
pnpm install --reporter=append-only
```

Install dependencies for a specific project:

```bash
pnpm --dir ./frontend install
```

# 🗁 Adding Packages

Add a package to the project:

```bash
pnpm add express
```

Add multiple packages:

```bash
pnpm add express cors dotenv
```

Add a development dependency:

```bash
pnpm add -D typescript
```

Equivalent option:

```bash
pnpm add --save-dev typescript
```

Add a package as a production dependency:

```bash
pnpm add -P express
```

Equivalent option:

```bash
pnpm add --save-prod express
```

Add an optional dependency:

```bash
pnpm add -O sharp
```

Add a package with an exact version:

```bash
pnpm add react@19.0.0
```

Add a package using a version range:

```bash
pnpm add lodash@^4.17.21
```

Add a package from a Git repository:

```bash
pnpm add github:user/repository
```

Add a package from a specific Git branch:

```bash
pnpm add github:user/repository#branch-name
```

Add a package from a local directory:

```bash
pnpm add ../shared-library
```

Add a package from a tarball:

```bash
pnpm add ./package.tgz
```

# 🗁 Removing Packages

Remove a dependency:

```bash
pnpm remove express
```

Remove a development dependency:

```bash
pnpm remove typescript
```

Remove multiple dependencies:

```bash
pnpm remove express cors dotenv
```

Remove a package from a workspace:

```bash
pnpm --filter frontend remove lodash
```

# 🗁 Updating Packages

Update all dependencies within their declared version ranges:

```bash
pnpm update
```

Short form:

```bash
pnpm up
```

Update a specific package:

```bash
pnpm update react
```

Update multiple packages:

```bash
pnpm update react vite typescript
```

Update development dependencies:

```bash
pnpm update --dev
```

Update production dependencies:

```bash
pnpm update --prod
```

Update to the latest available versions, including versions outside existing ranges:

```bash
pnpm update --latest
```

Update a package to the latest version:

```bash
pnpm update react --latest
```

Update interactive package selections:

```bash
pnpm update --interactive
```

Update only packages matching a pattern:

```bash
pnpm update "@types/*"
```

# 🗁 Package Information

List installed packages:

```bash
pnpm list
```

List dependencies at the top level:

```bash
pnpm list --depth 0
```

List all dependency levels:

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

List outdated dependencies:

```bash
pnpm outdated
```

Show the dependency tree:

```bash
pnpm why express
```

Display why a package is installed:

```bash
pnpm why react
```

Display the package installation location:

```bash
pnpm root
```

Display the global package installation location:

```bash
pnpm root --global
```

# 🗁 Running Scripts

Run a script defined in `package.json`:

```bash
pnpm run dev
```

Run a build script:

```bash
pnpm run build
```

Run tests:

```bash
pnpm run test
```

Run linting:

```bash
pnpm run lint
```

Run a script without explicitly using `run`:

```bash
pnpm dev
```

Execute a script with arguments:

```bash
pnpm run test -- --watch
```

Pass arguments to a script:

```bash
pnpm run build -- --mode production
```

List available scripts:

```bash
pnpm run
```

Run a command from a package:

```bash
pnpm exec tsc --version
```

Run a local executable:

```bash
pnpm exec eslint .
```

Run a package without permanently adding it to the project:

```bash
pnpm dlx create-vite@latest my-app
```

Run a specific package version:

```bash
pnpm dlx create-next-app@latest my-app
```

# 🗁 Global Packages

Install a global package:

```bash
pnpm add --global typescript
```

Short form:

```bash
pnpm add -g typescript
```

Install multiple global packages:

```bash
pnpm add -g typescript eslint prettier
```

List global packages:

```bash
pnpm list --global
```

Remove a global package:

```bash
pnpm remove --global typescript
```

Update global packages:

```bash
pnpm update --global
```

Display the global package directory:

```bash
pnpm root --global
```

Set up the global executable directory:

```bash
pnpm setup
```

After running `pnpm setup`, restart the terminal or reload the shell configuration if necessary.

# 🗁 Package Execution with pnpm dlx

Create a Vite project:

```bash
pnpm dlx create-vite@latest my-app
```

Create a Next.js project:

```bash
pnpm dlx create-next-app@latest my-app
```

Run TypeScript directly:

```bash
pnpm dlx tsx index.ts
```

Run Prettier:

```bash
pnpm dlx prettier --write .
```

Run ESLint:

```bash
pnpm dlx eslint .
```

The `dlx` command downloads and executes a package without adding it as a permanent project dependency.

# 🗁 Lockfile Management

Generate or update the lockfile:

```bash
pnpm install
```

Install exactly from the existing lockfile:

```bash
pnpm install --frozen-lockfile
```

Regenerate the lockfile:

```bash
pnpm install --lockfile-only
```

Remove the lockfile and reinstall dependencies:

```bash
rm pnpm-lock.yaml
pnpm install
```

Check whether the lockfile is compatible with the current project configuration:

```bash
pnpm install --frozen-lockfile
```

The `pnpm-lock.yaml` file records the resolved dependency graph. Commit it to version control to ensure reproducible installations.

# 🗁 Store Management

Display the pnpm content-addressable store location:

```bash
pnpm store path
```

Inspect store status:

```bash
pnpm store status
```

Prune unreferenced packages from the store:

```bash
pnpm store prune
```

The store is shared between projects where possible. Pruning removes packages that are no longer referenced by project lockfiles known to pnpm.

# 🗁 Cache Management

Display the pnpm store location:

```bash
pnpm store path
```

Clean unused packages:

```bash
pnpm store prune
```

Reinstall project dependencies:

```bash
rm -rf node_modules
pnpm install
```

Clear the pnpm store only when necessary:

```bash
pnpm store prune
```

Unlike some package managers, pnpm does not provide a general-purpose `pnpm cache clean` command equivalent to npm's cache-cleaning command. The content-addressable store is managed through pnpm store commands.

# 🗁 Workspace Management

pnpm workspaces allow multiple packages to be managed inside a single repository.

Create a workspace configuration file named `pnpm-workspace.yaml`:

```yaml
packages:
  - "apps/*"
  - "packages/*"
```

Example monorepo structure:

```text
my-monorepo/
├── apps/
│   ├── web/
│   │   └── package.json
│   └── api/
│       └── package.json
├── packages/
│   ├── ui/
│   │   └── package.json
│   └── shared/
│       └── package.json
├── package.json
├── pnpm-lock.yaml
└── pnpm-workspace.yaml
```

Install dependencies for all workspace packages:

```bash
pnpm install
```

Run a script in every workspace package:

```bash
pnpm -r run build
```

Run tests recursively:

```bash
pnpm -r run test
```

List workspace packages:

```bash
pnpm -r list
```

Execute a command in every package:

```bash
pnpm -r exec tsc --noEmit
```

Run a command in parallel:

```bash
pnpm -r --parallel run dev
```

Run a command sequentially:

```bash
pnpm -r --workspace-concurrency=1 run build
```

# 🗁 Filtering Workspace Packages

Run a script in a specific package:

```bash
pnpm --filter web run dev
```

Build a specific package:

```bash
pnpm --filter web run build
```

Run tests in a package:

```bash
pnpm --filter api run test
```

Select a package by directory:

```bash
pnpm --filter "./apps/web" run build
```

Select a package and its dependencies:

```bash
pnpm --filter web... run build
```

Select a package and its dependents:

```bash
pnpm --filter "...web" run build
```

Select a package and its entire dependency and dependent graph:

```bash
pnpm --filter "...web..." run build
```

Select packages matching a pattern:

```bash
pnpm --filter "@company/*" run build
```

Exclude a package:

```bash
pnpm --filter "!web" run test
```

Install dependencies for a specific workspace package:

```bash
pnpm --filter web install
```

Add a dependency to a specific workspace package:

```bash
pnpm --filter web add react
```

Add a shared package to a workspace package:

```bash
pnpm --filter web add @company/ui --workspace
```

The `--filter` option supports package names, directory selectors, and dependency-graph selectors. The exact selection behavior depends on the selector used.

# 🗁 Workspace Dependency Management

Add a local workspace package as a dependency:

```bash
pnpm --filter web add @company/ui --workspace
```

Use the workspace protocol in `package.json`:

```json
{
  "dependencies": {
    "@company/ui": "workspace:*"
  }
}
```

Use a compatible workspace version:

```json
{
  "dependencies": {
    "@company/shared": "workspace:^"
  }
}
```

Use a workspace package with a specific version:

```json
{
  "dependencies": {
    "@company/shared": "workspace:1.0.0"
  }
}
```

The `workspace:` protocol ensures that the dependency resolves to a local workspace package rather than an unrelated package from a registry.

# 🗁 Workspace Root Commands

Run a command from the workspace root:

```bash
pnpm -w run build
```

Short form:

```bash
pnpm -w run test
```

Add a root development dependency:

```bash
pnpm add -D -w typescript
```

Add a root package dependency:

```bash
pnpm add -w dotenv
```

Remove a root dependency:

```bash
pnpm remove -w dotenv
```

# 🗁 Creating and Publishing Packages

Initialize a package:

```bash
pnpm init
```

Initialize a package with defaults where supported:

```bash
pnpm init
```

Create a package tarball:

```bash
pnpm pack
```

Publish a package:

```bash
pnpm publish
```

Publish a public package:

```bash
pnpm publish --access public
```

Publish a package with a specific tag:

```bash
pnpm publish --tag beta
```

Publish without running lifecycle scripts:

```bash
pnpm publish --ignore-scripts
```

Preview package contents:

```bash
pnpm pack --dry-run
```

The exact behavior of publishing options depends on the package registry and pnpm version. Configure registry authentication before publishing private or public packages.

# 🗁 Registry Configuration

Display the configured registry:

```bash
pnpm config get registry
```

Set the npm registry:

```bash
pnpm config set registry https://registry.npmjs.org/
```

Use a different registry for an installation:

```bash
pnpm install --registry=https://registry.npmjs.org/
```

Display all configuration:

```bash
pnpm config list
```

Set a scoped registry:

```bash
pnpm config set @company:registry https://registry.example.com/
```

Remove a configuration value:

```bash
pnpm config delete registry
```

# 🗁 Authentication and Private Registries

Log in to a registry:

```bash
pnpm login
```

Log out:

```bash
pnpm logout
```

Check the authenticated registry user:

```bash
pnpm whoami
```

Install a private package:

```bash
pnpm add @company/private-package
```

Example `.npmrc` configuration:

```ini
registry=https://registry.npmjs.org/

@company:registry=https://registry.example.com/
```

Configure a token using an environment variable:

```ini
//registry.example.com/:_authToken=${NPM_TOKEN}
```

Set the token in the shell:

```bash
export NPM_TOKEN="your-token"
```

Keep registry tokens out of source control. Use CI/CD secret management for automated deployments.

# 🗁 Configuration Management

Display a configuration value:

```bash
pnpm config get registry
```

Set a configuration value:

```bash
pnpm config set registry https://registry.npmjs.org/
```

List configuration values:

```bash
pnpm config list
```

Delete a configuration value:

```bash
pnpm config delete registry
```

Use a project-level `.npmrc` file:

```ini
save-exact=false
strict-peer-dependencies=true
auto-install-peers=true
```

Configure the package manager version in `package.json`:

```json
{
  "packageManager": "pnpm@10.0.0"
}
```

Pinning the package manager version helps maintain consistent package-manager behavior across developer machines and CI environments.

# 🗁 Dependency Overrides

Override a transitive dependency version:

```json
{
  "pnpm": {
    "overrides": {
      "lodash": "4.17.21"
    }
  }
}
```

Override a dependency for a specific package:

```json
{
  "pnpm": {
    "overrides": {
      "some-package>lodash": "4.17.21"
    }
  }
}
```

Use an override to replace a dependency with a fork:

```json
{
  "pnpm": {
    "overrides": {
      "some-package": "npm:some-fork@1.0.0"
    }
  }
}
```

Apply the updated dependency graph:

```bash
pnpm install
```

Overrides should be used carefully because they can introduce compatibility problems with packages expecting different dependency versions.

# 🗁 Peer Dependency Management

Install a package while allowing peer dependency resolution:

```bash
pnpm add react
```

Disable automatic peer dependency installation:

```bash
pnpm install --no-auto-install-peers
```

Disable strict peer dependency enforcement:

```bash
pnpm install --no-strict-peer-dependencies
```

Display dependency information:

```bash
pnpm list --depth 0
```

Peer dependencies express compatibility requirements between packages. Review peer dependency warnings instead of automatically suppressing them.

# 🗁 Dependency Patching

Create a patch for an installed dependency:

```bash
pnpm patch some-package@1.0.0
```

Edit the extracted package files in the directory reported by pnpm.

Commit the patch:

```bash
pnpm patch-commit /path/to/extracted-package
```

The patch is recorded in the project and can be applied during subsequent installations.

Example project structure:

```text
project/
├── patches/
│   └── some-package@1.0.0.patch
├── package.json
├── pnpm-lock.yaml
└── pnpm-workspace.yaml
```

Review patches after upgrading the affected dependency because a patch may no longer apply cleanly to a newer version.

# 🗁 Package Deployment and Production Installation

Install production dependencies:

```bash
pnpm install --prod
```

Install from the lockfile:

```bash
pnpm install --frozen-lockfile
```

Run a production build:

```bash
pnpm run build
```

Deploy using a clean installation:

```bash
pnpm install --frozen-lockfile
pnpm run build
```

For a production environment, use a reproducible installation process and ensure that required build tools are available during the build stage.

# 🗁 CI/CD Commands

Install dependencies in CI:

```bash
pnpm install --frozen-lockfile
```

Run tests:

```bash
pnpm run test
```

Run linting:

```bash
pnpm run lint
```

Build the application:

```bash
pnpm run build
```

Build all workspace packages:

```bash
pnpm -r run build
```

Run tests for affected workspace packages:

```bash
pnpm --filter "...[origin/main]" run test
```

A typical CI sequence:

```bash
corepack enable
pnpm install --frozen-lockfile
pnpm run lint
pnpm run test
pnpm run build
```

Ensure the CI environment uses the same pnpm major version as the project.

# 🗁 Environment Variables

Set an environment variable for a command:

```bash
NODE_ENV=production pnpm run build
```

Set multiple environment variables:

```bash
NODE_ENV=production API_URL=https://api.example.com pnpm run build
```

Load environment variables from a file using a compatible utility:

```bash
pnpm dlx dotenv-cli -e .env.production -- pnpm run build
```

Display environment variables:

```bash
pnpm exec node -e "console.log(process.env.NODE_ENV)"
```

Environment variables should not contain hardcoded production secrets in committed files.

# 🗁 Security and Auditing

Run a dependency security audit:

```bash
pnpm audit
```

Audit production dependencies:

```bash
pnpm audit --prod
```

Audit a specific severity level:

```bash
pnpm audit --audit-level high
```

Fix compatible dependency vulnerabilities by updating packages:

```bash
pnpm update
```

Inspect dependency information:

```bash
pnpm why package-name
```

Review security advisories and test dependency updates before deploying them. An audit does not guarantee that an application is free of vulnerabilities.

# 🗁 Troubleshooting

Check pnpm version:

```bash
pnpm --version
```

Check Node.js version:

```bash
node --version
```

Check the package manager location:

```bash
which pnpm
```

On Windows PowerShell:

```powershell
Get-Command pnpm
```

Check the configured registry:

```bash
pnpm config get registry
```

Check the pnpm store location:

```bash
pnpm store path
```

Inspect installed dependencies:

```bash
pnpm list --depth 0
```

Inspect why a package is installed:

```bash
pnpm why package-name
```

Reinstall dependencies:

```bash
rm -rf node_modules
pnpm install
```

Reinstall from the lockfile:

```bash
pnpm install --frozen-lockfile
```

Check store integrity:

```bash
pnpm store status
```

Prune unused store packages:

```bash
pnpm store prune
```

Run installation with detailed logging:

```bash
pnpm install --reporter=ndjson
```

# 🗁 Common Problems and Solutions

**pnpm command not found**

Check the installation:

```bash
pnpm --version
```

Install pnpm:

```bash
npm install --global pnpm
```

Configure the global executable directory:

```bash
pnpm setup
```

Restart the terminal after changing the PATH.

**Lockfile is incompatible or outdated**

Run:

```bash
pnpm install
```

Then commit the updated lockfile.

**Frozen lockfile installation fails**

Check whether `package.json` and `pnpm-lock.yaml` are synchronized:

```bash
pnpm install
```

Commit the updated `pnpm-lock.yaml` and retry:

```bash
pnpm install --frozen-lockfile
```

**Peer dependency warnings**

Inspect the dependency tree:

```bash
pnpm list --depth 0
```

Check the package requiring the peer dependency:

```bash
pnpm why package-name
```

Install a compatible peer dependency or adjust the package versions.

**Private registry authentication fails**

Check the registry:

```bash
pnpm config get registry
```

Check authentication:

```bash
pnpm whoami
```

Verify the registry URL and authentication token in `.npmrc`.

**Package installation fails**

Check the network connection and registry:

```bash
pnpm config get registry
```

Retry with detailed output:

```bash
pnpm install --reporter=append-only
```

**Workspace package cannot be resolved**

Verify the workspace configuration:

```yaml
packages:
  - "apps/*"
  - "packages/*"
```

Check package names and workspace dependencies in each `package.json`, then run:

```bash
pnpm install
```

# 🗁 npm vs Yarn vs pnpm

| Feature | npm | Yarn | pnpm |
|---|---|---|---|
| Package installation | Supported | Supported | Supported |
| Lockfile | `package-lock.json` | `yarn.lock` | `pnpm-lock.yaml` |
| Workspace support | Supported | Supported | Supported |
| Global packages | Supported | Supported | Supported |
| Package execution | `npx` | `yarn dlx` | `pnpm dlx` |
| Disk efficiency | Traditional installation | Depends on configuration | Content-addressable store |
| Monorepo support | Workspaces | Workspaces | Workspaces and filtering |
| Strict dependency isolation | Limited | Depends on linker configuration | Strong default isolation |
| Registry support | Supported | Supported | Supported |

# 🗁 Common pnpm Options

| Option | Description |
|---|---|
| `-D` | Add a development dependency |
| `-P` | Add a production dependency |
| `-O` | Add an optional dependency |
| `-g` | Operate on global packages |
| `-w` | Operate at the workspace root |
| `-r` | Run a command recursively |
| `--filter` | Select workspace packages |
| `--latest` | Update to the latest available versions |
| `--prod` | Select production dependencies |
| `--dev` | Select development dependencies |
| `--frozen-lockfile` | Prevent lockfile modification during installation |
| `--lockfile-only` | Update the lockfile without installing packages |
| `--ignore-scripts` | Skip lifecycle scripts |
| `--offline` | Use locally available packages where possible |
| `--prefer-offline` | Prefer locally available packages |
| `--reporter` | Select installation output format |
| `--workspace` | Restrict dependency resolution to workspace packages |
| `--no-save` | Avoid saving dependency changes |
| `--no-optional` | Skip optional dependencies |
| `--no-verify-store-integrity` | Disable store integrity verification |
| `--recursive` | Run commands recursively |
| `--parallel` | Run recursive scripts in parallel |
| `--workspace-concurrency` | Control recursive execution concurrency |

# 🗁 Quick Command Cheat Sheet

| Task | Command |
|---|---|
| Check version | `pnpm --version` |
| Show help | `pnpm help` |
| Initialize project | `pnpm init` |
| Install dependencies | `pnpm install` |
| Frozen installation | `pnpm install --frozen-lockfile` |
| Add package | `pnpm add package-name` |
| Add dev dependency | `pnpm add -D package-name` |
| Add global package | `pnpm add -g package-name` |
| Remove package | `pnpm remove package-name` |
| Update dependencies | `pnpm update` |
| Update all to latest | `pnpm update --latest` |
| List dependencies | `pnpm list` |
| List top-level packages | `pnpm list --depth 0` |
| Find dependency usage | `pnpm why package-name` |
| Run script | `pnpm run script-name` |
| Execute package binary | `pnpm exec command` |
| Run temporary package | `pnpm dlx package-name` |
| Run tests | `pnpm test` |
| Run build | `pnpm build` |
| Run recursive scripts | `pnpm -r run build` |
| Filter workspace | `pnpm --filter package-name run build` |
| Check outdated packages | `pnpm outdated` |
| Audit dependencies | `pnpm audit` |
| Display store path | `pnpm store path` |
| Check store status | `pnpm store status` |
| Prune store | `pnpm store prune` |
| Publish package | `pnpm publish` |
| Create package archive | `pnpm pack` |
| Configure registry | `pnpm config set registry URL` |
| Display configuration | `pnpm config list` |

# 🗁 Best Practices

* Commit `pnpm-lock.yaml` to version control.
* Use `pnpm install --frozen-lockfile` in CI/CD pipelines.
* Pin the package manager version through the `packageManager` field in `package.json`.
* Use `pnpm add -D` for development-only dependencies.
* Use workspace protocols for internal monorepo dependencies.
* Use `--filter` to target individual packages in large workspaces.
* Keep shared dependencies at the workspace root only when they are genuinely shared.
* Use `pnpm why` to investigate unexpected dependency installations.
* Review peer dependency warnings rather than suppressing them automatically.
* Use `pnpm audit` to identify known dependency vulnerabilities.
* Store private registry credentials outside committed source files.
* Avoid disabling lifecycle scripts unless their effects are understood.
* Test dependency upgrades before merging them.
* Keep the lockfile synchronized with `package.json`.
* Use frozen lockfile installations for reproducible builds.
* Prefer `pnpm dlx` for temporary package execution.
* Use the official pnpm documentation to verify version-specific options.

# 🗁 Official Documentation

* [pnpm Official Website](https://pnpm.io/)
* [pnpm Installation](https://pnpm.io/installation)
* [pnpm CLI Reference](https://pnpm.io/pnpm-cli)
* [pnpm Commands](https://pnpm.io/cli/install)
* [pnpm Workspace Documentation](https://pnpm.io/workspaces)
* [pnpm Filtering](https://pnpm.io/filtering)
* [pnpm Configuration](https://pnpm.io/npmrc)
* [pnpm Settings](https://pnpm.io/settings)
* [pnpm Workspaces](https://pnpm.io/workspaces)
* [pnpm GitHub Repository](https://github.com/pnpm/pnpm)
