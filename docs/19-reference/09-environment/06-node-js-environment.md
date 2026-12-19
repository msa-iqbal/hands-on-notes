# Node.js Environment

Node.js is a JavaScript runtime built on the V8 JavaScript engine. It allows developers to execute JavaScript outside web browsers and provides APIs for building backend services, command-line applications, automation tools, APIs, and development utilities.

Understanding the Node.js environment is essential for managing runtime versions, package managers, environment variables, project configuration, dependencies, and application execution.

# 🗁 Node.js Environment Overview

A typical Node.js development environment consists of:

| Component | Description |
|---|---|
| Node.js | JavaScript runtime |
| V8 | JavaScript engine |
| npm | Default Node.js package manager |
| npx | Executes package binaries and commands |
| Corepack | Package-manager version management utility |
| pnpm | Efficient package manager |
| Yarn | Alternative package manager |
| nvm | Node.js version manager |
| Node REPL | Interactive JavaScript environment |
| `package.json` | Project metadata and configuration |
| `node_modules` | Installed project dependencies |
| `.npmrc` | npm configuration file |
| `.nvmrc` | Node.js version declaration for compatible version managers |
| `.env` | Common application environment-variable file |

# 🗁 Checking Node.js Installation

Check whether Node.js is installed:

```bash
node --version
```

Short form:

```bash
node -v
```

Check the npm version:

```bash
npm --version
```

Check the executable location:

```bash
command -v node
command -v npm
```

Display the Node.js executable path:

```bash
node -p "process.execPath"
```

Display detailed runtime information:

```bash
node -p "process.versions"
```

Check the current Node.js architecture:

```bash
node -p "process.arch"
```

Common architecture values:

| Architecture | Description |
|---|---|
| `x64` | 64-bit Intel/AMD architecture |
| `arm64` | 64-bit ARM architecture |
| `ia32` | 32-bit x86 architecture |

Display the operating system platform:

```bash
node -p "process.platform"
```

Common platform values include:

| Value | Operating System |
|---|---|
| `linux` | Linux |
| `darwin` | macOS |
| `win32` | Windows |

# 🗁 Installing Node.js

Node.js can be installed using official installers, operating-system package managers, or version managers.

### 🖆 Official Installer

Download Node.js from:

<https://nodejs.org/>

The official website provides:

* LTS releases for stable production use.
* Current releases for newer runtime features.
* Platform-specific installers and binary distributions.

Verify the installation:

```bash
node --version
npm --version
```

### 🖆 Linux Installation

On Debian and Ubuntu systems, Node.js may be installed from the distribution repositories:

```bash
sudo apt update
sudo apt install nodejs npm
```

Check the installed versions:

```bash
node --version
npm --version
```

Distribution repositories may provide older versions. For projects requiring specific runtime versions, consider a version manager.

### 🖆 macOS Installation

Using Homebrew:

```bash
brew install node
```

Verify:

```bash
node --version
npm --version
```

### 🖆 Windows Installation

Using Windows Package Manager:

```powershell
winget install OpenJS.NodeJS.LTS
```

Alternatively, download the official Windows installer from:

<https://nodejs.org/>

Verify the installation in PowerShell:

```powershell
node --version
npm --version
```

# 🗁 Node.js Version Management

Different projects may require different Node.js versions. A version manager allows developers to switch between runtime versions without repeatedly installing and uninstalling Node.js.

Common version managers include:

| Tool | Platform | Description |
|---|---|---|
| nvm | Linux and macOS | Shell-based Node.js version manager |
| nvm-windows | Windows | Node.js version manager for Windows |
| fnm | Cross-platform | Fast Node.js version manager |
| Volta | Cross-platform | JavaScript toolchain manager |
| asdf | Cross-platform | Multi-language version manager |

### 🖆 Using nvm

Install nvm by following its official instructions:

<https://github.com/nvm-sh/nvm>

List available Node.js versions:

```bash
nvm ls-remote
```

Install the latest LTS release:

```bash
nvm install --lts
```

Install a specific version:

```bash
nvm install 22
```

Switch to a version:

```bash
nvm use 22
```

Set the default version:

```bash
nvm alias default 22
```

Display installed versions:

```bash
nvm ls
```

Display the active version:

```bash
nvm current
```

Remove a version:

```bash
nvm uninstall 22
```

### 🖆 Using fnm

Install fnm according to its official documentation:

<https://github.com/Schniz/fnm>

Install the latest LTS version:

```bash
fnm install --lts
```

Install a specific version:

```bash
fnm install 22
```

Switch versions:

```bash
fnm use 22
```

Set the default version:

```bash
fnm default 22
```

List installed versions:

```bash
fnm list
```

### 🖆 Using Volta

Official documentation:

<https://docs.volta.sh/>

Install a Node.js version:

```bash
volta install node@22
```

Install a package-manager version:

```bash
volta install pnpm
```

Display the active toolchain:

```bash
volta list
```

# 🗁 Node.js Version Declaration

A project can declare its required Node.js version so that developers and deployment environments use compatible runtimes.

### 🖆 Using `.nvmrc`

Create a `.nvmrc` file:

```text
22
```

Use the declared version with nvm:

```bash
nvm use
```

Install the version specified by the file if necessary:

```bash
nvm install
```

### 🖆 Using `package.json`

Declare supported Node.js versions:

```json
{
  "engines": {
    "node": ">=22 <23",
    "npm": ">=10"
  }
}
```

The `engines` field communicates compatibility requirements. Enforcement depends on the package manager and its configuration.

For npm, strict engine enforcement can be enabled through:

```bash
npm config set engine-strict true
```

# 🗁 Node.js Environment Variables

Node.js applications can access environment variables through `process.env`.

Display environment variables:

```javascript
console.log(process.env);
```

Read a specific environment variable:

```javascript
console.log(process.env.NODE_ENV);
```

Set a variable before starting an application.

Linux and macOS:

```bash
NODE_ENV=development node app.js
```

Windows PowerShell:

```powershell
$env:NODE_ENV = "development"
node app.js
```

Windows Command Prompt:

```cmd
set NODE_ENV=development
node app.js
```

Read and validate environment variables:

```javascript
const port = Number(process.env.PORT || 3000);

if (!Number.isInteger(port) || port < 1 || port > 65535) {
    throw new Error("Invalid PORT environment variable");
}

console.log(`Server port: ${port}`);
```

### 🖆 Common Node.js Environment Variables

| Variable | Description |
|---|---|
| `NODE_ENV` | Common application environment indicator |
| `NODE_OPTIONS` | Runtime options passed to Node.js |
| `NODE_PATH` | Additional module lookup paths |
| `NODE_EXTRA_CA_CERTS` | Additional trusted certificate authorities |
| `NODE_TLS_REJECT_UNAUTHORIZED` | Controls TLS certificate verification behavior |
| `PATH` | Executable search paths |
| `HOME` | User home directory on Unix-like systems |
| `USERPROFILE` | User profile directory on Windows |
| `TEMP` | Temporary directory on Windows |
| `TMPDIR` | Temporary directory on Unix-like systems |

`NODE_ENV` is a widely used application convention rather than a special Node.js runtime mode.

Avoid disabling TLS certificate verification in production environments.

# 🗁 Node.js Process Information

Node.js exposes information about the running process through the global `process` object.

Display the Node.js version:

```javascript
console.log(process.version);
```

Display all runtime versions:

```javascript
console.log(process.versions);
```

Display the current working directory:

```javascript
console.log(process.cwd());
```

Display the executable path:

```javascript
console.log(process.execPath);
```

Display command-line arguments:

```javascript
console.log(process.argv);
```

Display process ID:

```javascript
console.log(process.pid);
```

Display platform:

```javascript
console.log(process.platform);
```

Display architecture:

```javascript
console.log(process.arch);
```

Display memory usage:

```javascript
console.log(process.memoryUsage());
```

Display the current environment:

```javascript
console.log(process.env.NODE_ENV);
```

# 🗁 Node.js REPL

REPL stands for Read-Eval-Print Loop. It provides an interactive environment for executing JavaScript statements.

Start the REPL:

```bash
node
```

Example:

```javascript
> const name = "Hands-on-Notes";
> console.log(`Hello, ${name}`);
Hello, Hands-on-Notes
```

Perform calculations:

```javascript
> 10 + 20
30
```

Inspect an object:

```javascript
> const user = { name: "Alex", role: "Developer" };
> user
```

Execute asynchronous code:

```javascript
> await Promise.resolve("Completed")
'Completed'
```

Display available REPL commands:

```javascript
.help
```

Exit the REPL:

```javascript
.exit
```

Alternatively, press `Ctrl + D`.

# 🗁 Node.js Project Structure

A typical Node.js project may use the following directory structure:

```text
my-node-project/
├── src/
│   ├── config/
│   ├── controllers/
│   ├── services/
│   ├── routes/
│   ├── middleware/
│   └── app.js
├── tests/
├── scripts/
├── public/
├── .env
├── .env.example
├── .gitignore
├── .npmrc
├── .nvmrc
├── package.json
├── package-lock.json
└── README.md
```

| File or Directory | Purpose |
|---|---|
| `src/` | Application source code |
| `config/` | Application configuration |
| `controllers/` | Request-handling logic |
| `services/` | Business logic |
| `routes/` | Application routes |
| `middleware/` | Middleware functions |
| `tests/` | Automated tests |
| `scripts/` | Automation and maintenance scripts |
| `public/` | Static assets |
| `.env` | Local environment variables |
| `.env.example` | Example environment configuration |
| `.gitignore` | Git exclusion rules |
| `.npmrc` | npm configuration |
| `.nvmrc` | Node.js version declaration |
| `package.json` | Project metadata and scripts |
| `package-lock.json` | npm dependency lockfile |
| `README.md` | Project documentation |

This is a common organizational pattern, not a mandatory Node.js project structure.

# 🗁 package.json

`package.json` is the primary project manifest for Node.js packages and applications.

Create a package manifest:

```bash
npm init -y
```

Example:

```json
{
  "name": "my-node-project",
  "version": "1.0.0",
  "description": "A Node.js application",
  "main": "src/app.js",
  "type": "module",
  "scripts": {
    "start": "node src/app.js",
    "dev": "node --watch src/app.js",
    "test": "node --test"
  },
  "engines": {
    "node": ">=22"
  }
}
```

Important fields:

| Field | Description |
|---|---|
| `name` | Package name |
| `version` | Package version |
| `description` | Package description |
| `main` | CommonJS package entry point |
| `type` | Controls interpretation of `.js` files |
| `scripts` | Custom executable project commands |
| `dependencies` | Runtime dependencies |
| `devDependencies` | Development dependencies |
| `peerDependencies` | Dependencies expected from consuming projects |
| `optionalDependencies` | Optional dependencies |
| `engines` | Runtime and package-manager compatibility requirements |

### 🖆 CommonJS and ES Modules

Node.js supports two major JavaScript module systems.

**CommonJS:**

```javascript
const fs = require("node:fs");

module.exports = {
    message: "Hello from CommonJS"
};
```

**ES Modules:**

```javascript
import fs from "node:fs";

export const message = "Hello from ES Modules";
```

Set the project module type in `package.json`:

```json
{
  "type": "module"
}
```

With this configuration:

* `.js` files are interpreted as ES modules.
* `.cjs` files are interpreted as CommonJS modules.
* `.mjs` files are interpreted as ES modules.

Without an explicit `"type"` declaration, `.js` files follow Node.js package-scope rules and may be interpreted as CommonJS. Module syntax detection and warnings can vary by Node.js version.

# 🗁 npm Package Manager

npm is the default package manager distributed with Node.js.

Check npm:

```bash
npm --version
```

Initialize a project:

```bash
npm init
```

Create a default package manifest:

```bash
npm init -y
```

Install a package:

```bash
npm install express
```

Install a development dependency:

```bash
npm install --save-dev eslint
```

Install a package globally:

```bash
npm install --global typescript
```

Install dependencies from the project manifest:

```bash
npm install
```

Install dependencies according to an existing lockfile:

```bash
npm ci
```

List installed packages:

```bash
npm list
```

Display globally installed packages:

```bash
npm list --global --depth=0
```

Remove a package:

```bash
npm uninstall express
```

Update dependencies:

```bash
npm update
```

Display outdated dependencies:

```bash
npm outdated
```

Display package information:

```bash
npm view express
```

Execute a package binary:

```bash
npx eslint .
```

# 🗁 npm Scripts

Scripts allow developers to define reusable project commands inside `package.json`.

Example:

```json
{
  "scripts": {
    "start": "node src/app.js",
    "dev": "node --watch src/app.js",
    "test": "node --test",
    "lint": "eslint .",
    "build": "tsc"
  }
}
```

Run a script:

```bash
npm run dev
```

Run the start script:

```bash
npm start
```

Run tests:

```bash
npm test
```

List available scripts:

```bash
npm run
```

Pass arguments to a script:

```bash
npm run lint -- --fix
```

# 🗁 Node.js Package Managers

Several package managers support Node.js projects.

| Package Manager | Description |
|---|---|
| npm | Default Node.js package manager |
| pnpm | Efficient package manager using a content-addressable store |
| Yarn | Alternative package manager with multiple generations |
| Bun | JavaScript runtime and package manager with Node.js compatibility |

### 🖆 pnpm

Install pnpm according to its official documentation:

<https://pnpm.io/>

Initialize a project:

```bash
pnpm init
```

Install dependencies:

```bash
pnpm install
```

Add a package:

```bash
pnpm add express
```

Add a development dependency:

```bash
pnpm add -D eslint
```

Run a script:

```bash
pnpm dev
```

### 🖆 Yarn

Official documentation:

<https://yarnpkg.com/>

Initialize a project:

```bash
yarn init
```

Install dependencies:

```bash
yarn install
```

Add a package:

```bash
yarn add express
```

Add a development dependency:

```bash
yarn add --dev eslint
```

Run a script:

```bash
yarn dev
```

Use the package manager and lockfile selected by the project rather than mixing package managers unnecessarily.

# 🗁 .env Configuration

A `.env` file is a common way to store local application configuration.

Example:

```env
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://user:password@localhost:5432/app
APP_NAME=Hands-on-Notes
```

Node.js supports loading environment variables from a file using the `--env-file` option in supported versions.

Run an application with an environment file:

```bash
node --env-file=.env src/app.js
```

Load multiple environment files:

```bash
node --env-file=.env --env-file=.env.local src/app.js
```

When the same variable appears in multiple files, later files take precedence over earlier files. Variables already present in the process environment take precedence over values loaded from these files.

Read the variables:

```javascript
const port = Number(process.env.PORT || 3000);
const environment = process.env.NODE_ENV || "development";

console.log({ port, environment });
```

### 🖆 Using dotenv

The `dotenv` package is another common solution for loading `.env` files.

Install:

```bash
npm install dotenv
```

For CommonJS:

```javascript
require("dotenv").config();
```

For ES Modules:

```javascript
import "dotenv/config";
```

Use the variables:

```javascript
const port = process.env.PORT || 3000;

console.log(`Application port: ${port}`);
```

Add local environment files to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

Create `.env.example` with non-secret configuration placeholders:

```env
NODE_ENV=development
PORT=3000
DATABASE_URL=
```

# 🗁 Node.js Runtime Options

Node.js supports command-line options that control runtime behavior.

Display help:

```bash
node --help
```

Display version:

```bash
node --version
```

Execute inline JavaScript:

```bash
node -e "console.log('Hello Node.js')"
```

Execute a script:

```bash
node app.js
```

Run a script with a memory limit:

```bash
node --max-old-space-size=4096 app.js
```

Enable experimental features where supported:

```bash
node --experimental-strip-types app.ts
```

This example depends on the installed Node.js version and its TypeScript support. It does not replace a full TypeScript build or type-checking workflow.

Inspect available V8 options:

```bash
node --v8-options
```

# 🗁 Node.js Watch Mode

Node.js includes a built-in watch mode for automatically restarting applications when watched files change.

Run an application in watch mode:

```bash
node --watch app.js
```

Watch multiple entry points:

```bash
node --watch src/app.js src/server.js
```

Enable watch mode through an npm script:

```json
{
  "scripts": {
    "dev": "node --watch src/app.js"
  }
}
```

Run:

```bash
npm run dev
```

For larger development environments, tools such as Nodemon may provide additional monitoring and restart configuration.

# 🗁 Node.js Debugging

Node.js provides debugging capabilities through the V8 Inspector protocol.

Start an application with debugging enabled:

```bash
node --inspect app.js
```

Pause execution at the beginning:

```bash
node --inspect-brk app.js
```

Specify a debugging port:

```bash
node --inspect=127.0.0.1:9229 app.js
```

The default Inspector port is `9229`.

Node.js can be debugged using:

* Chrome DevTools.
* Visual Studio Code.
* Other tools compatible with the V8 Inspector protocol.

Avoid exposing the debugging interface to untrusted networks. Debugging access can provide substantial control over the running process.

# 🗁 Node.js Diagnostics

Node.js provides built-in diagnostic information and tools.

Display process memory usage:

```bash
node -e "console.log(process.memoryUsage())"
```

Display event loop and process information using the built-in performance APIs:

```javascript
import { performance } from "node:perf_hooks";

const start = performance.now();

for (let i = 0; i < 1_000_000; i++) {
    Math.sqrt(i);
}

const end = performance.now();

console.log(`Execution time: ${(end - start).toFixed(2)} ms`);
```

Generate a diagnostic report:

```bash
node --report-on-fatalerror app.js
```

Generate a report on an uncaught exception:

```bash
node --report-uncaught-exception app.js
```

Generate a heap snapshot through the Inspector or the appropriate diagnostic interfaces when investigating memory problems.

# 🗁 Node.js Security Configuration

Security should be considered throughout the Node.js development lifecycle.

Recommended practices:

* Keep Node.js and dependencies updated.
* Use supported LTS releases for production applications.
* Audit dependencies for known vulnerabilities.
* Avoid executing untrusted JavaScript.
* Validate and sanitize external input.
* Store credentials outside source code.
* Restrict filesystem and network permissions.
* Use HTTPS and verify TLS certificates.
* Avoid exposing Inspector ports publicly.
* Review third-party packages before installing them.

Audit dependencies:

```bash
npm audit
```

Attempt compatible fixes:

```bash
npm audit fix
```

Display dependency information:

```bash
npm ls
```

Check for outdated packages:

```bash
npm outdated
```

Do not automatically apply force upgrades without reviewing potential breaking changes.

# 🗁 Node.js Troubleshooting

### 🖆 Node.js Command Not Found

**Problem:** The terminal reports that `node` is not recognized or cannot be found.

Check the executable:

```bash
command -v node
```

On Windows:

```powershell
Get-Command node
```

Inspect PATH:

Linux and macOS:

```bash
echo "$PATH"
```

Windows:

```powershell
$env:Path
```

Verify the Node.js installation and version-manager initialization.

### 🖆 Incorrect Node.js Version

**Problem:** A project requires a different Node.js version.

Check the active version:

```bash
node --version
```

With nvm:

```bash
nvm ls
nvm use 22
```

With fnm:

```bash
fnm list
fnm use 22
```

Verify again:

```bash
node --version
```

### 🖆 npm Permission Errors

**Problem:** npm reports permission errors when installing packages globally.

Inspect the global installation prefix:

```bash
npm config get prefix
```

Inspect npm configuration:

```bash
npm config list
```

Consider using a Node.js version manager or configuring a user-owned global package directory instead of repeatedly using elevated privileges.

### 🖆 Module Not Found

**Problem:** Node.js cannot resolve an installed dependency.

Check the dependency:

```bash
npm list express
```

Install project dependencies:

```bash
npm install
```

Verify the import or require statement and confirm that the package is installed in the expected project.

### 🖆 Port Already in Use

**Problem:** The application cannot bind to the requested port.

On Linux and macOS:

```bash
lsof -i :3000
```

On Windows:

```powershell
Get-NetTCPConnection -LocalPort 3000 -ErrorAction SilentlyContinue
```

Choose another available port or identify and stop the process that owns the port.

### 🖆 Environment Variable Is Undefined

**Problem:** `process.env` does not contain the expected variable.

Inspect the value:

```javascript
console.log(process.env.API_URL);
```

Verify that the variable is exported or loaded from the expected environment file.

For example:

```bash
API_URL=https://api.example.com node app.js
```

# 🗁 Best Practices

* Use an actively supported Node.js LTS release for production applications.
* Use a version manager when working across multiple projects.
* Declare the expected runtime version in project configuration.
* Commit the appropriate dependency lockfile.
* Use `npm ci` for reproducible npm dependency installation in CI environments.
* Keep runtime dependencies separate from development dependencies.
* Validate environment variables when the application starts.
* Keep secrets out of Git repositories.
* Use `.env.example` to document required configuration.
* Avoid mixing npm, pnpm, and Yarn lockfiles without a deliberate migration strategy.
* Use ES Modules or CommonJS consistently within a project.
* Use Node.js built-in APIs when third-party dependencies are unnecessary.
* Use watch mode for lightweight local development.
* Use automated tests and dependency auditing.
* Monitor memory consumption and application performance.
* Use graceful shutdown handling for long-running services.

# 🗁 References

* Node.js Official Website: <https://nodejs.org/>
* Node.js Documentation: <https://nodejs.org/docs/latest/api/>
* Node.js CLI Documentation: <https://nodejs.org/api/cli.html>
* Node.js Environment Variables: <https://nodejs.org/api/environment_variables.html>
* npm Documentation: <https://docs.npmjs.com/>
* nvm Documentation: <https://github.com/nvm-sh/nvm>
* fnm Documentation: <https://github.com/Schniz/fnm>
* Volta Documentation: <https://docs.volta.sh/>
* pnpm Documentation: <https://pnpm.io/>
* Yarn Documentation: <https://yarnpkg.com/>
* dotenv Documentation: <https://github.com/motdotla/dotenv>
