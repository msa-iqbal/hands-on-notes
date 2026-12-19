# NPM Scripts

NPM scripts provide a standardized way to automate development, testing, building, deployment, and maintenance tasks in Node.js projects.

Scripts are defined in the `scripts` property of `package.json` and executed through npm commands. They help teams maintain consistent workflows without requiring everyone to remember long command sequences.

# 🗁 What Are NPM Scripts?

An npm script is a named command stored in `package.json`.

For example:

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "scripts": {
    "start": "node server.js",
    "dev": "node --watch server.js",
    "build": "tsc",
    "test": "node --test",
    "lint": "eslint ."
  }
}
```

Each property inside `scripts` represents a command that npm can execute.

| Script | Purpose |
|---|---|
| `start` | Start the application |
| `dev` | Run the development environment |
| `build` | Compile or build the project |
| `test` | Execute automated tests |
| `lint` | Check source code quality |

# 🗁 Running NPM Scripts

**Run a named script**

```bash
npm run dev
npm run build
npm run lint
```

The general syntax is:

```bash
npm run <script-name>
```

**List available scripts**

```bash
npm run
```

This displays the scripts defined in the current package.

**Using the `run-script` alias**

```bash
npm run-script build
```

`npm run-script` is an alias for `npm run`.

# 🗁 Special Script Commands

Some scripts have dedicated npm commands that do not require `run`.

| Command | Script executed |
|---|---|
| `npm start` | `start` |
| `npm test` | `test` |
| `npm stop` | `stop` |
| `npm restart` | `restart` |

Examples:

```bash
npm start
npm test
npm stop
npm restart
```

Important distinctions:

* `npm start` executes the `start` script. If it is missing and `server.js` exists in the package root, npm defaults to `node server.js`.
* `npm test` requires a configured `test` script. npm does not automatically choose a test runner.
* `npm stop` executes the configured `stop` script.
* `npm restart` executes the configured `restart` script when available. Otherwise, npm can use the package's stop and start lifecycle behavior.

For scripts without special aliases, use `npm run`.

# 🗁 Passing Arguments to Scripts

Arguments can be passed to a script after `--`.

```bash
npm run test -- --watch
```

If the script is:

```json
{
  "scripts": {
    "test": "node --test"
  }
}
```

The command passes `--watch` to the underlying Node.js process.

Other examples:

```bash
npm run dev -- --port 4000
npm run lint -- --fix
npm run build -- --watch
```

The `--` separator tells npm that subsequent arguments belong to the script rather than npm itself.

# 🗁 Running Multiple Commands

You can combine shell commands inside an npm script.

**Sequential execution with `&&`**

```json
{
  "scripts": {
    "check": "npm run lint && npm run test"
  }
}
```

The second command runs only if the first succeeds.

**Sequential execution with `;`**

```json
{
  "scripts": {
    "check": "npm run lint; npm run test"
  }
}
```

The second command runs even if the first fails, assuming the shell supports this syntax.

**Build and test workflow**

```json
{
  "scripts": {
    "build": "tsc",
    "test": "node --test",
    "verify": "npm run build && npm run test"
  }
}
```

Execute:

```bash
npm run verify
```

Shell operators and quoting can differ across operating systems. For complex cross-platform workflows, prefer Node.js scripts or tools such as `npm-run-all` and `concurrently`.

# 🗁 Script Execution Environment

Npm provides a special environment when running scripts.

**Local binary PATH**

Npm automatically adds the package's local `node_modules/.bin` directory to the `PATH` used by scripts. Relevant parent `node_modules/.bin` directories may also be included.

This means you can execute locally installed tools without specifying their full paths or using `npx`.

For example:

```bash
npm install --save-dev eslint typescript
```

Then define:

```json
{
  "scripts": {
    "lint": "eslint .",
    "build": "tsc"
  }
}
```

Run:

```bash
npm run lint
npm run build
```

Npm finds the locally installed executables.

**Current working directory**

Npm normally runs a package script from the package root, regardless of the directory from which you invoked npm.

For example:

```text
my-project/
├── package.json
├── node_modules/
└── src/
    └── modules/
```

If you execute `npm run build` from `src/modules`, the script still runs with the package root as its working directory.

In workspaces, the selected workspace's package root is used.

**Useful environment variables**

Npm exposes several environment variables to scripts.

| Variable | Description |
|---|---|
| `npm_lifecycle_event` | Name of the currently executing lifecycle event |
| `npm_package_name` | Package name |
| `npm_package_version` | Package version |
| `npm_package_json` | Path to the package's `package.json` |
| `npm_config_*` | Npm configuration values exposed to the script |
| `INIT_CWD` | Directory from which the user initially invoked npm |
| `PATH` | Search path containing local package binaries |

Example:

```json
{
  "scripts": {
    "info": "node -e \"console.log('Event:', process.env.npm_lifecycle_event); console.log('Package:', process.env.npm_package_name)\""
  }
}
```

Run:

```bash
npm run info
```

The output includes the lifecycle event and package name.

You can inspect the original invocation directory with:

```javascript
console.log(process.env.INIT_CWD);
```

`INIT_CWD` is useful when a script needs to know where the user started the npm command. It is not necessarily the script's current working directory.

# 🗁 Shell Selection

Npm executes scripts through a system shell.

Default shells:

| Operating system | Default shell |
|---|---|
| Linux | `/bin/sh` |
| macOS | `/bin/sh` |
| Windows | `cmd.exe` |

You can configure the shell using npm's `script-shell` setting.

```bash
npm config set script-shell "/bin/bash"
```

On Windows, a different shell can be configured when installed and appropriate for the project.

Inspect the current setting:

```bash
npm config get script-shell
```

Reset it to the default:

```bash
npm config delete script-shell
```

Be aware that shell-specific syntax, environment variable assignment, command chaining, and quoting may behave differently between environments.

# 🗁 Pre and Post Scripts

Npm supports automatic pre and post hooks for user-defined scripts.

For a script named `build`, npm can execute:

1. `prebuild`
2. `build`
3. `postbuild`

Example:

```json
{
  "scripts": {
    "prebuild": "npm run clean",
    "build": "tsc",
    "postbuild": "node scripts/report-build.js",
    "clean": "node scripts/clean.js"
  }
}
```

Run:

```bash
npm run build
```

Execution sequence:

```text
prebuild
   |
   v
build
   |
   v
postbuild
```

If the main script fails, npm does not continue with its post hook.

**Important behavior**

* Pre and post hooks are automatically associated with user-defined scripts invoked through `npm run`.
* Running `npm run prebuild` explicitly does not automatically execute `preprebuild` or `postprebuild`.
* Built-in lifecycle events have special rules. Do not assume every event supports automatic pre and post hooks.
* `ignore-scripts` changes whether automatic hooks execute.

# 🗁 Common NPM Scripts

A typical application may define the following scripts:

```json
{
  "scripts": {
    "dev": "node --watch server.js",
    "start": "node server.js",
    "build": "tsc",
    "test": "node --test",
    "lint": "eslint .",
    "format": "prettier --write .",
    "typecheck": "tsc --noEmit",
    "clean": "node scripts/clean.js",
    "preview": "node preview.js",
    "db:migrate": "node scripts/migrate.js"
  }
}
```

The exact commands depend on the tools and architecture used by the project.

**Development**

```bash
npm run dev
```

Starts a development server or watcher.

**Production**

```bash
npm start
```

Starts the application using the configured production command.

**Build**

```bash
npm run build
```

Compiles source code or generates production assets.

**Testing**

```bash
npm test
```

Runs the configured test suite.

For Node.js projects using the built-in test runner:

```json
{
  "scripts": {
    "test": "node --test"
  }
}
```

**Code quality**

```bash
npm run lint
npm run format
npm run typecheck
```

**Database migration**

```bash
npm run db:migrate
```

The colon in `db:migrate` is simply part of the script name. It can help organize related commands.

# 🗁 NPM Lifecycle Events

Npm scripts can also run automatically during package installation, publishing, packing, and versioning.

Lifecycle events are different from ordinary scripts: npm invokes them as part of specific package operations.

# 🗁 Installation Lifecycle

The installation lifecycle includes:

| Event | Purpose |
|---|---|
| `preinstall` | Runs before the package's installation step |
| `install` | Runs during installation |
| `postinstall` | Runs after installation |
| `prepare` | Performs preparation tasks in supported installation and packaging contexts |

Example:

```json
{
  "scripts": {
    "preinstall": "node scripts/check-environment.js",
    "install": "node scripts/install.js",
    "postinstall": "node scripts/setup.js",
    "prepare": "node scripts/prepare.js"
  }
}
```

These events do not all run in every installation context.

Important details:

* Installation lifecycle scripts can execute code supplied by third-party dependencies.
* Packages with a `binding.gyp` file may have a default native build behavior when no explicit `install` or `preinstall` script overrides it.
* `npm rebuild` can trigger package installation lifecycle scripts.
* Registry-installed dependencies and Git dependencies have different lifecycle behavior.

# 🗁 Understanding the Prepare Event

`prepare` is commonly used to generate distributable files before a package is consumed or published.

Example:

```json
{
  "scripts": {
    "build": "tsc",
    "prepare": "npm run build"
  }
}
```

The `prepare` lifecycle event is relevant in several contexts:

* When installing the current local package without arguments.
* Before a package is packed.
* Before a package is published.
* When installing Git dependencies, where preparation may be required.

A dependency installed from an ordinary registry tarball does not generally run its `prepare` script as part of the consumer's installation.

This distinction matters when publishing libraries that distribute generated JavaScript or type declarations.

# 🗁 Publishing Lifecycle

Publishing-related lifecycle events include:

| Event | Purpose |
|---|---|
| `prepublishOnly` | Runs immediately before `npm publish` |
| `prepack` | Runs before package tarball creation |
| `postpack` | Runs after package tarball creation |
| `publish` | Runs as part of the publishing lifecycle |
| `postpublish` | Runs after publishing |

Example:

```json
{
  "scripts": {
    "prepublishOnly": "npm test",
    "prepack": "npm run build",
    "postpack": "node scripts/cleanup.js"
  }
}
```

**Important distinctions**

* `prepublishOnly` runs before `npm publish`, not during normal `npm install`.
* `prepack` runs before creating a package tarball, including operations such as `npm pack` and `npm publish`.
* `postpack` runs after the packing operation.
* Publishing lifecycle events are associated with publishing operations; they should not be treated as ordinary user-defined script hooks.

**The deprecated `prepublish` event**

The historical `prepublish` lifecycle event has confusing behavior and is deprecated.

Prefer:

* `prepare` for package preparation in supported local, Git, and packaging contexts.
* `prepublishOnly` for checks that should run exclusively before publishing.

# 🗁 Version Lifecycle

Npm provides lifecycle events around package version changes.

| Event | Purpose |
|---|---|
| `preversion` | Runs before the package version is changed |
| `version` | Runs after the version is updated but before the commit or tag |
| `postversion` | Runs after the version operation completes |

Example:

```json
{
  "scripts": {
    "preversion": "npm test",
    "version": "npm run build",
    "postversion": "git push --follow-tags"
  }
}
```

Execute:

```bash
npm version patch
```

The version lifecycle can be useful for validation, rebuilding artifacts, and automating release workflows.

Be careful with scripts that push commits or tags: those operations have external side effects.

# 🗁 Test and Start Lifecycle Events

Common built-in lifecycle names include:

* `pretest`
* `test`
* `posttest`
* `prestart`
* `start`
* `poststart`
* `prerestart`
* `restart`
* `postrestart`

For example:

```json
{
  "scripts": {
    "pretest": "npm run lint",
    "test": "node --test",
    "posttest": "node scripts/test-report.js",
    "prestart": "node scripts/check-config.js",
    "start": "node server.js"
  }
}
```

Run:

```bash
npm test
npm start
```

The associated lifecycle behavior applies to these built-in npm commands. It is not a rule that every lifecycle event automatically receives arbitrary pre and post hooks.

# 🗁 Lifecycle Execution Flow

The following diagram illustrates a simplified package publishing workflow.

```mermaid
flowchart TD
    A["Developer runs npm publish"] --> B["prepublishOnly"]
    B --> C["prepare"]
    C --> D["prepack"]
    D --> E["Create package tarball"]
    E --> F["postpack"]
    F --> G["Publish package"]
    G --> H["postpublish"]
```

The exact events and their execution depend on the npm operation and package context.

# 🗁 Cross-Platform Environment Variables

Environment variable assignment differs between shells.

**POSIX syntax**

```json
{
  "scripts": {
    "build": "NODE_ENV=production node build.js"
  }
}
```

This syntax works in common POSIX shells but does not work directly in the default Windows `cmd.exe` shell.

**Cross-platform solution with cross-env**

Install:

```bash
npm install --save-dev cross-env
```

Configure:

```json
{
  "scripts": {
    "build": "cross-env NODE_ENV=production node build.js"
  }
}
```

Now the same script works across supported operating systems.

**Using Node.js directly**

You can also set environment variables inside a Node.js script:

```javascript
process.env.NODE_ENV = "production";

console.log(process.env.NODE_ENV);
```

This avoids shell-specific assignment syntax, although it only affects the current Node.js process and its child processes.

# 🗁 Environment Files and NPM Scripts

Npm does not automatically load `.env` files merely because a script is executed.

For example, this does not automatically read `.env`:

```json
{
  "scripts": {
    "dev": "node server.js"
  }
}
```

Use an appropriate environment-loading mechanism.

One option is the `dotenv` package:

```bash
npm install dotenv
```

Load it in your application:

```javascript
import "dotenv/config";

console.log(process.env.DATABASE_URL);
```

Alternatively, use a Node.js version and command configuration that explicitly supports environment-file loading.

Keep secrets out of `package.json` and source control.

# 🗁 Useful NPM Script Options

Npm supports several options that change script execution behavior.

**Run only when a script exists**

```bash
npm run deploy --if-present
```

If the requested script is missing, npm does not fail solely because of its absence.

This is useful in repositories where not every package defines every optional script.

**Ignore lifecycle scripts**

```bash
npm install --ignore-scripts
```

This prevents installation lifecycle scripts from running.

For `npm run` and other commands that explicitly request a script, the requested script still runs, but its automatic pre and post hooks are suppressed when `ignore-scripts` is enabled.

**Run lifecycle scripts in the foreground**

```bash
npm install --foreground-scripts
```

This is useful when debugging installation scripts because their output appears more directly in the terminal.

**Run scripts in a workspace**

```bash
npm run build --workspace=api
```

Run a script across configured workspaces:

```bash
npm run build --workspaces
```

Include the root project when running workspace scripts:

```bash
npm run build --workspaces --include-workspace-root
```

**Inspect available scripts**

```bash
npm run
```

**Inspect environment variables**

```bash
npm run env
```

If no custom `env` script exists, npm prints the environment variables available to scripts.

If an `env` script is defined, npm executes that script instead.

# 🗁 Managing Scripts with npm pkg

The `npm pkg` command can read and modify `package.json`.

**Read the scripts property**

```bash
npm pkg get scripts
```

**Add a script**

```bash
npm pkg set "scripts.dev=node --watch server.js"
```

**Add multiple scripts**

```bash
npm pkg set "scripts.build=tsc" "scripts.test=node --test"
```

**Remove a script**

```bash
npm pkg delete scripts.dev
```

**Read a specific script**

```bash
npm pkg get scripts.build
```

These commands are useful for automating package configuration without manually editing JSON.

# 🗁 Script Naming Conventions

Use clear and predictable names.

Recommended examples:

```text
dev
start
build
test
lint
format
typecheck
clean
preview
db:migrate
db:seed
test:unit
test:integration
build:production
```

Naming guidelines:

* Use short, descriptive names.
* Use lowercase names.
* Use colons to group related commands.
* Keep development and production commands distinct.
* Avoid ambiguous names.
* Document scripts that perform destructive or external operations.
* Avoid using lifecycle event names for unrelated custom tasks.

In particular, do not casually define an `install` script for an ordinary development command. `install` has lifecycle meaning and can run during package installation.

# 🗁 Practical Project Example

Consider a Node.js application with this structure:

```text
my-app/
├── package.json
├── package-lock.json
├── server.js
├── src/
│   └── index.js
├── scripts/
│   ├── clean.js
│   └── check-config.js
└── tests/
    └── app.test.js
```

A practical `package.json`:

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "node --watch server.js",
    "start": "node server.js",
    "build": "node --check server.js",
    "test": "node --test",
    "lint": "eslint .",
    "clean": "node scripts/clean.js",
    "prebuild": "npm run clean",
    "prestart": "node scripts/check-config.js",
    "verify": "npm run lint && npm test"
  }
}
```

Install the required development tools:

```bash
npm install --save-dev eslint
```

Run the development server:

```bash
npm run dev
```

Run tests:

```bash
npm test
```

Run the complete verification workflow:

```bash
npm run verify
```

Build the project:

```bash
npm run build
```

Start the application:

```bash
npm start
```

The example uses Node.js built-in functionality for development, basic syntax checking, and testing. The lint command requires ESLint to be installed and configured.

# 🗁 Troubleshooting NPM Scripts

**Command not found**

Example:

```text
sh: tsc: not found
```

Possible causes:

* The package is not installed.
* The executable is not available in the current package.
* The command is misspelled.
* Dependencies have not been installed.

Solutions:

```bash
npm install
npm install --save-dev typescript
npm run build
```

**Script does not execute**

Inspect the scripts:

```bash
npm pkg get scripts
```

Run the script explicitly:

```bash
npm run build
```

Check the script name and the current package directory.

**Windows environment variable error**

A command such as:

```bash
NODE_ENV=production node server.js
```

may fail under Windows `cmd.exe`.

Use `cross-env`:

```bash
npm install --save-dev cross-env
```

```json
{
  "scripts": {
    "start:production": "cross-env NODE_ENV=production node server.js"
  }
}
```

**Pre or post script is not executing**

Check:

* Whether the script is invoked through `npm run`.
* Whether the corresponding hook name is correct.
* Whether `ignore-scripts` is enabled.
* Whether the script belongs to a built-in lifecycle event with special behavior.

**Unexpected working directory**

Remember that npm normally executes scripts from the package root.

Use:

```javascript
console.log(process.cwd());
console.log(process.env.INIT_CWD);
```

This helps distinguish the script's working directory from the directory where npm was originally invoked.

**Lifecycle script fails during installation**

Inspect the package's lifecycle scripts and the error output.

Useful commands:

```bash
npm install --foreground-scripts
npm rebuild
```

If you need to avoid installation scripts temporarily:

```bash
npm install --ignore-scripts
```

Packages that require native compilation or generated artifacts may not function correctly when their installation scripts are skipped.

**Shell syntax fails**

A command that works in Bash may not work in Windows `cmd.exe`.

Use cross-platform tools, Node.js scripts, or configure a consistent shell for the development environment.

# 🗁 NPM Script Best Practices

1. Keep scripts focused on one responsibility.
2. Use meaningful names.
3. Use `&&` when later commands must depend on earlier success.
4. Prefer local project tools over globally installed tools.
5. Keep operating-system-specific shell syntax to a minimum.
6. Use `cross-env` when cross-platform environment assignment is required.
7. Avoid embedding passwords, API keys, or other secrets.
8. Use lifecycle hooks only when their automatic execution is appropriate.
9. Run tests and validation before publishing.
10. Document scripts that modify databases, deploy services, or perform destructive operations.
11. Avoid unnecessary nested npm processes when a direct command or Node.js orchestrator is clearer.
12. Review dependency installation scripts when working with untrusted packages.

# 🗁 Security Considerations

Npm scripts can execute arbitrary shell commands and JavaScript code.

A package may contain:

```json
{
  "scripts": {
    "postinstall": "node scripts/setup.js"
  }
}
```

This code can run automatically when the package is installed in relevant contexts.

Security practices:

* Review unfamiliar dependencies before installing them.
* Inspect lifecycle scripts when evaluating a package.
* Use `--ignore-scripts` when installation scripts are not needed and you want to suppress them.
* Keep credentials in secure environment configuration.
* Avoid running npm commands with unnecessary elevated privileges.
* Review scripts before executing commands copied from external sources.

# 🗁 Exercises

1. Create a Node.js project and define `dev`, `start`, and `test` scripts.
2. Add an ESLint dependency and create a `lint` script.
3. Create a `verify` script that runs linting and testing sequentially.
4. Define `prebuild` and `postbuild` hooks and observe their execution order.
5. Create a script that prints `npm_lifecycle_event` and `npm_package_name`.
6. Pass a custom argument to a script using `--`.
7. Configure a cross-platform environment variable using `cross-env`.
8. Create a `prepare` script and test its behavior in a local package.
9. Create a `prepublishOnly` script and observe when it runs.
10. Use `npm pkg set` to add and remove package scripts.
11. Run a script from a project subdirectory and inspect `process.cwd()` and `INIT_CWD`.
12. Test the difference between `npm run env` with and without a custom `env` script.

# 🗁 Quick Reference

| Command | Description |
|---|---|
| `npm run` | List available scripts |
| `npm run dev` | Execute a custom script |
| `npm start` | Execute the start lifecycle |
| `npm test` | Execute the test lifecycle |
| `npm stop` | Execute the stop lifecycle |
| `npm restart` | Execute the restart lifecycle |
| `npm run build -- --watch` | Pass arguments to a script |
| `npm run deploy --if-present` | Skip a missing optional script |
| `npm run build --workspace=api` | Execute a workspace script |
| `npm run build --workspaces` | Execute scripts across workspaces |
| `npm install --ignore-scripts` | Suppress installation lifecycle scripts |
| `npm install --foreground-scripts` | Show installation script output in the foreground |
| `npm pkg get scripts` | Read configured scripts |
| `npm pkg set "scripts.dev=node server.js"` | Add or update a script |
| `npm pkg delete scripts.dev` | Remove a script |

Npm scripts are a core part of Node.js project automation. A well-designed script collection makes development, testing, building, and release processes repeatable across machines and team members.
