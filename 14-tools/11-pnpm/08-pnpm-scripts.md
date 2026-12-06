# pnpm Scripts

pnpm scripts provide a convenient way to automate development tasks defined in a project's `package.json`.

Instead of repeatedly typing long commands, developers can define reusable scripts for building applications, running development servers, executing tests, checking code quality, formatting files, and managing deployments.

pnpm supports npm-compatible package scripts while providing additional capabilities for workspace execution and package management.

# 🗁 Learning Objectives

By the end of this document, you will understand:

* How package scripts work in pnpm.
* How to define and execute scripts.
* How to pass arguments to scripts.
* How to use pre and post lifecycle scripts.
* How to execute local binaries.
* How to chain commands.
* How to manage environment variables.
* How to run scripts in workspace packages.
* How to use pnpm script execution options.
* How to troubleshoot script-related problems.

# 🗁 What Are Package Scripts?

Package scripts are commands defined inside the `scripts` property of `package.json`.

Example:

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "test": "vitest",
    "lint": "eslint ."
  }
}
```

Each script has:

* A script name, such as `build`.
* A command, such as `vite build`.

You execute a script using:

```bash
pnpm run build
```

# 🗁 Why Use pnpm Scripts?

Scripts improve development workflow by providing:

* Reusable commands.
* Consistent project operations.
* Easier onboarding for developers.
* Automated build and test workflows.
* Simplified CI/CD integration.
* Centralized task definitions.
* Convenient execution of project-local tools.

# 🗁 Creating a package.json

Initialize a project:

```bash
mkdir my-project
cd my-project
pnpm init
```

The command creates a `package.json` file.

Add scripts:

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "scripts": {
    "hello": "echo Hello from pnpm",
    "dev": "node src/index.js",
    "test": "node --test"
  }
}
```

# 🗁 Running Scripts

Use `pnpm run` to execute a named package script.

```bash
pnpm run hello
```

Expected output:

```text
Hello from pnpm
```

The `run` keyword can be omitted for certain scripts:

```bash
pnpm hello
```

However, using `pnpm run` is explicit and helps distinguish package scripts from pnpm commands.

# 🗁 Common Script Examples

A typical JavaScript project may define:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "test": "vitest",
    "test:watch": "vitest --watch",
    "lint": "eslint .",
    "format": "prettier --write .",
    "typecheck": "tsc --noEmit"
  }
}
```

Run individual scripts:

```bash
pnpm run dev
pnpm run build
pnpm run test
pnpm run lint
pnpm run format
pnpm run typecheck
```

# 🗁 Running Scripts Without Arguments

You can run a script without additional arguments:

```bash
pnpm run build
```

If the project defines:

```json
{
  "scripts": {
    "build": "vite build"
  }
}
```

pnpm executes the corresponding command.

# 🗁 Passing Arguments to Scripts

Use `--` to separate pnpm options from arguments intended for the script.

Example:

```json
{
  "scripts": {
    "test": "vitest"
  }
}
```

Run:

```bash
pnpm run test -- --coverage
```

The additional argument is passed to Vitest.

Another example:

```json
{
  "scripts": {
    "dev": "vite"
  }
}
```

Run:

```bash
pnpm run dev -- --host 0.0.0.0
```

The application receives the additional host option.

# 🗁 Script Arguments and Positional Parameters

Node.js scripts can receive command-line arguments.

Create `scripts/greet.js`:

```javascript
const name = process.argv[2] ?? "Developer";

console.log(`Hello, ${name}!`);
```

Define the script:

```json
{
  "scripts": {
    "greet": "node scripts/greet.js"
  }
}
```

Run:

```bash
pnpm run greet -- Muhammad
```

Expected output:

```text
Hello, Muhammad!
```

# 🗁 Listing Available Scripts

Use:

```bash
pnpm run
```

This displays the available package scripts.

Example:

```text
Lifecycle scripts:
  test
    node --test

Commands available via "pnpm run":
  build
    vite build
  dev
    vite
  lint
    eslint .
```

The exact output depends on the project configuration.

# 🗁 Script Execution Environment

When pnpm runs a package script, it prepares an execution environment.

Important behavior includes:

* The script normally runs with the package directory as its working directory.
* Local executable binaries are added to the `PATH`.
* Environment variables are available to the process.
* The shell executes the configured command.

For example:

```json
{
  "scripts": {
    "build": "tsc && vite build"
  }
}
```

pnpm executes the TypeScript compiler followed by Vite.

The second command runs only if the first command succeeds because `&&` requires the preceding command to exit successfully.

# 🗁 Local Binary Execution

When you install development tools locally, pnpm makes their executable binaries available to package scripts.

Install TypeScript:

```bash
pnpm add -D typescript
```

Define:

```json
{
  "scripts": {
    "typecheck": "tsc --noEmit"
  }
}
```

Run:

```bash
pnpm run typecheck
```

You do not need to provide the full path to the TypeScript executable.

Other common local tools include:

* Vite.
* ESLint.
* Prettier.
* Vitest.
* Jest.
* Webpack.
* Rollup.
* TypeScript.

# 🗁 The PATH Environment Variable

pnpm adds appropriate local executable directories to the script's `PATH`.

This allows commands such as:

```json
{
  "scripts": {
    "build": "vite build",
    "lint": "eslint ."
  }
}
```

to use locally installed tools.

Inspect the PATH from a script:

```json
{
  "scripts": {
    "show-path": "node -e \"console.log(process.env.PATH)\""
  }
}
```

Run:

```bash
pnpm run show-path
```

This can help troubleshoot executable resolution problems.

# 🗁 Pre and Post Lifecycle Scripts

pnpm supports conventional pre and post script hooks.

If you define:

```json
{
  "scripts": {
    "prebuild": "node scripts/prepare.js",
    "build": "vite build",
    "postbuild": "node scripts/cleanup.js"
  }
}
```

Running:

```bash
pnpm run build
```

normally executes the lifecycle sequence:

```mermaid
flowchart TD
    A["pnpm run build"] --> B["prebuild"]
    B --> C["build"]
    C --> D["postbuild"]
```

The pre and post hooks run around the matching script when lifecycle execution is enabled.

If a preceding lifecycle command fails, subsequent commands in the sequence do not run.

# 🗁 Important Lifecycle Considerations

Do not assume every script name has automatic lifecycle behavior.

For example:

```json
{
  "scripts": {
    "pretest": "node scripts/setup.js",
    "test": "vitest",
    "posttest": "node scripts/cleanup.js"
  }
}
```

The conventional hooks apply to the corresponding script.

Some lifecycle behaviors are configurable through pnpm settings. Review the installed pnpm version's documentation before relying on automatic hooks in complex workflows.

# 🗁 Running Scripts with pnpm exec

`pnpm exec` executes a command in the context of the project, making local binaries available.

Example:

```bash
pnpm exec eslint .
```

This is useful when you want to execute a local tool without defining a package script.

Other examples:

```bash
pnpm exec prettier --check .
pnpm exec tsc --noEmit
pnpm exec vitest run
```

# 🗁 pnpm exec vs pnpm run

| Command | Purpose |
|---|---|
| `pnpm run build` | Executes the `build` script from `package.json` |
| `pnpm exec eslint .` | Executes the local ESLint binary directly |
| `pnpm run` | Lists package scripts |
| `pnpm dlx <package>` | Downloads and executes a package without adding it as a project dependency |

Use package scripts for repeatable project operations. Use `pnpm exec` for direct execution of project-local tools.

# 🗁 Running One-Time Tools with pnpm dlx

`pnpm dlx` downloads a package and executes its command without permanently adding it to the project's dependencies.

Example:

```bash
pnpm dlx cowsay "Hello pnpm"
```

This is useful for occasional utilities and command-line tools.

For repeatable project workflows, prefer installing the tool as a dependency and defining a package script.

# 🗁 Chaining Commands

Shell operators can combine multiple commands in a script.

**Using `&&`:**

```json
{
  "scripts": {
    "build": "tsc && vite build"
  }
}
```

The second command runs only if the first succeeds.

**Using `||`:**

```json
{
  "scripts": {
    "check": "node scripts/check.js || echo Check failed"
  }
}
```

The fallback command runs if the first command fails.

**Using `;`:**

```json
{
  "scripts": {
    "tasks": "node scripts/first.js; node scripts/second.js"
  }
}
```

The second command runs after the first regardless of its exit status, although the overall shell exit status is generally determined by the last command.

Use these operators carefully because shell behavior can vary between environments.

# 🗁 Cross-Platform Script Compatibility

Shell syntax differs between Linux, macOS, and Windows.

For example:

```json
{
  "scripts": {
    "dev": "NODE_ENV=development node src/index.js"
  }
}
```

This environment-variable assignment is not directly portable to the default Windows command shell.

For cross-platform scripts, use `cross-env`:

```bash
pnpm add -D cross-env
```

Configure:

```json
{
  "scripts": {
    "dev": "cross-env NODE_ENV=development node src/index.js"
  }
}
```

This provides a more consistent environment-variable assignment across supported operating systems.

# 🗁 Environment Variables

Scripts can access environment variables from the operating system.

Example:

```json
{
  "scripts": {
    "start": "node src/index.js"
  }
}
```

Set an environment variable in a Linux or macOS terminal:

```bash
NODE_ENV=production pnpm run start
```

In Node.js:

```javascript
console.log(process.env.NODE_ENV);
```

For Windows PowerShell:

```powershell
$env:NODE_ENV = "production"
pnpm run start
```

Do not commit sensitive credentials or secrets to `package.json`.

# 🗁 Using Environment Files

A project may use `.env` files to manage application configuration.

Example `.env`:

```env
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://localhost:5432/myapp
```

Node.js applications can load environment variables using a suitable environment-loading mechanism.

For example, with Node.js versions supporting `--env-file`:

```json
{
  "scripts": {
    "dev": "node --env-file=.env src/index.js"
  }
}
```

For applications using other runtimes or frameworks, follow their environment configuration conventions.

# 🗁 Script Naming Conventions

Use descriptive names that communicate the purpose of each command.

Example:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "build:production": "vite build --mode production",
    "test": "vitest run",
    "test:watch": "vitest",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "typecheck": "tsc --noEmit"
  }
}
```

Common naming conventions:

| Name | Typical Purpose |
|---|---|
| `dev` | Development server |
| `start` | Start application |
| `build` | Build production artifacts |
| `test` | Run tests |
| `lint` | Check code quality |
| `format` | Format source files |
| `typecheck` | Check TypeScript types |
| `clean` | Remove generated artifacts |
| `preview` | Preview production build |

# 🗁 Script Composition

One script can invoke another package script.

Example:

```json
{
  "scripts": {
    "lint": "eslint .",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "check": "pnpm run lint && pnpm run typecheck && pnpm run test"
  }
}
```

Run:

```bash
pnpm run check
```

This executes the validation steps sequentially.

A composed script is useful for standardizing common development and CI operations.

# 🗁 Cleaning Build Artifacts

A `clean` script can remove generated files.

Example:

```json
{
  "scripts": {
    "clean": "node scripts/clean.js"
  }
}
```

A simple Node.js implementation:

```javascript
import { rm } from "node:fs/promises";

await rm("dist", {
  recursive: true,
  force: true
});

console.log("Build artifacts removed.");
```

This approach avoids relying on shell-specific deletion commands.

Run:

```bash
pnpm run clean
```

# 🗁 Workspace Scripts

In a pnpm workspace, each package can define its own scripts.

Example:

```text
my-workspace/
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

Each package may define:

```json
{
  "scripts": {
    "build": "tsc",
    "test": "vitest run"
  }
}
```

Run a script in one package:

```bash
pnpm --filter @my-app/api run build
```

Run a script across all workspace packages:

```bash
pnpm -r run build
```

# 🗁 Recursive Script Execution

The recursive option executes a script across workspace packages.

```bash
pnpm -r run test
```

The long form is:

```bash
pnpm --recursive run test
```

Skip packages without the requested script:

```bash
pnpm -r --if-present run test
```

This is useful when different packages expose different scripts.

# 🗁 Workspace Script Filtering

Use `--filter` to select packages.

Run scripts in all applications:

```bash
pnpm --filter "./apps/*" run build
```

Run scripts in all libraries:

```bash
pnpm --filter "./packages/*" run test
```

Run a package and its dependencies:

```bash
pnpm --filter "@my-app/api..." run build
```

Run a package and its dependents:

```bash
pnpm --filter "...@my-app/shared" run test
```

Run scripts in packages changed since the main branch:

```bash
pnpm --filter "...[origin/main]" run test
```

# 🗁 Parallel Script Execution

pnpm supports parallel execution for workspace commands.

Example:

```bash
pnpm -r --parallel run lint
```

This is useful when tasks are independent.

Control concurrency:

```bash
pnpm -r --workspace-concurrency=3 run test
```

Stream output:

```bash
pnpm -r --stream run test
```

Avoid parallel execution when package dependencies require a specific build order.

# 🗁 Script Execution Options

| Option | Purpose |
|---|---|
| `--filter` | Select workspace packages |
| `-r` | Execute recursively |
| `--recursive` | Long form of recursive execution |
| `--if-present` | Skip packages without the script |
| `--parallel` | Execute tasks concurrently |
| `--stream` | Stream child-process output |
| `--workspace-concurrency` | Limit concurrent workspace tasks |
| `--` | Separate pnpm arguments from script arguments |

# 🗁 Practical Project Example

Let's create a small Node.js project using pnpm scripts.

# 🗁 Project Structure

```text
script-demo/
├── package.json
├── src/
│   └── index.js
└── scripts/
    └── clean.js
```

# 🗁 Create package.json

```json
{
  "name": "script-demo",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "node src/index.js",
    "start": "node src/index.js",
    "clean": "node scripts/clean.js",
    "hello": "node -e \"console.log('Hello from pnpm scripts')\""
  }
}
```

# 🗁 Create the Application

Create `src/index.js`:

```javascript
const port = process.env.PORT ?? "3000";

console.log(`Application running on port ${port}`);
```

# 🗁 Create the Clean Script

Create `scripts/clean.js`:

```javascript
import { rm } from "node:fs/promises";

await rm("dist", {
  recursive: true,
  force: true
});

console.log("Cleanup completed.");
```

# 🗁 Run the Scripts

```bash
pnpm run hello
pnpm run dev
pnpm run clean
```

Run the application with a custom port:

```bash
PORT=4000 pnpm run start
```

Expected output:

```text
Application running on port 4000
```

# 🗁 Script Execution Lifecycle

The following diagram illustrates a typical script execution process.

```mermaid
flowchart TD
    A["Run pnpm run build"] --> B["Read package.json"]
    B --> C["Resolve Script Name"]
    C --> D["Prepare PATH and Environment"]
    D --> E["Run prebuild if applicable"]
    E --> F["Execute Build Command"]
    F --> G["Run postbuild if applicable"]
    G --> H["Return Exit Status"]
```

# 🗁 Troubleshooting Script Problems

# 🗁 Script Not Found

**Problem:**

```text
ERR_PNPM_NO_SCRIPT Missing script: build
```

**Cause:**

The requested script is not defined in the current package's `package.json`.

**Solution:**

Inspect the available scripts:

```bash
pnpm run
```

Add the missing script:

```json
{
  "scripts": {
    "build": "vite build"
  }
}
```

# 🗁 Command Not Found

**Problem:**

```text
sh: vite: command not found
```

**Possible causes:**

* Vite is not installed.
* The dependency installation is incomplete.
* The command is running from the wrong package.

**Solution:**

Install Vite:

```bash
pnpm add -D vite
```

Then run:

```bash
pnpm run build
```

# 🗁 Arguments Are Not Passed Correctly

**Problem:**

Additional options are interpreted as pnpm arguments rather than application arguments.

**Solution:**

Use `--`:

```bash
pnpm run test -- --coverage
```

# 🗁 Environment Variables Are Missing

**Problem:**

The application cannot read an expected environment variable.

**Solution:**

Check how the variable is defined and whether the current shell supports the syntax.

For cross-platform scripts, consider `cross-env`.

Verify the variable inside the application:

```javascript
console.log(process.env.NODE_ENV);
```

# 🗁 Pre or Post Script Does Not Execute

**Problem:**

A lifecycle hook does not run as expected.

**Possible causes:**

* The hook name does not match the main script.
* Lifecycle execution settings have changed.
* The command was invoked through a different execution path.
* The hook is not a supported lifecycle event.

**Solution:**

Verify the exact script names and consult the installed pnpm version's lifecycle documentation.

Do not assume that every arbitrary `pre` or `post` script is automatically executed in every context.

# 🗁 Workspace Script Runs in the Wrong Package

**Problem:**

A script executes against an unexpected package.

**Solution:**

Use an explicit package filter:

```bash
pnpm --filter @my-app/api run build
```

For all workspace packages:

```bash
pnpm -r run build
```

# 🗁 Best Practices

* Use descriptive script names.
* Keep scripts focused on specific tasks.
* Use `pnpm run` for explicit package script execution.
* Use `pnpm exec` for direct local binary execution.
* Use `--` to separate script arguments.
* Keep secrets out of package manifests.
* Prefer cross-platform commands.
* Use Node.js scripts for complex filesystem operations.
* Use `&&` when subsequent steps depend on successful completion.
* Avoid unnecessary nested script chains.
* Use recursive execution for workspace-wide tasks.
* Use filters to target specific packages.
* Use dependency-aware execution for builds.
* Use parallel execution only for independent tasks.
* Keep CI/CD commands consistent with local development scripts.

# 🗁 Practice Exercises

**Exercise 1: Create Basic Scripts**

Create a project with `dev`, `build`, `test`, and `clean` scripts.

**Exercise 2: Pass Arguments**

Create a Node.js script that accepts a username from `process.argv`.

Execute it using:

```bash
pnpm run greet -- Developer
```

**Exercise 3: Use Lifecycle Scripts**

Define `prebuild`, `build`, and `postbuild`.

Run the build script and observe the execution sequence.

**Exercise 4: Use Local Binaries**

Install ESLint and Prettier as development dependencies.

Create `lint` and `format` scripts.

**Exercise 5: Create a Workspace**

Create three packages:

* `@demo/api`
* `@demo/web`
* `@demo/shared`

Define a `build` script in each package.

Run:

```bash
pnpm -r run build
```

**Exercise 6: Filter Workspace Scripts**

Build only the API and its workspace dependencies.

Then run tests for the shared package and its dependents.

**Exercise 7: Build a Validation Script**

Create a `check` script that runs linting, type checking, and tests sequentially.

# 🗁 Knowledge Check

1. Where are pnpm package scripts defined?
2. How do you execute a package script?
3. What is the purpose of `pnpm exec`?
4. How do you pass arguments to a script?
5. What are `prebuild` and `postbuild`?
6. How does pnpm make local binaries available to scripts?
7. Why is `cross-env` useful?
8. What does `pnpm -r run build` do?
9. How can you skip packages without a particular script?
10. When should you use parallel execution?
11. How do you execute a script in one workspace package?
12. Why should complex shell operations sometimes be moved into Node.js scripts?

# 🗁 Summary

pnpm scripts automate common development and project-management tasks through the `scripts` property in `package.json`.

Important commands include:

* `pnpm run <script>` for package scripts.
* `pnpm exec <command>` for local executable tools.
* `pnpm dlx <package>` for one-time package execution.
* `pnpm -r run <script>` for recursive workspace execution.
* `pnpm --filter <package> run <script>` for targeted package execution.

Well-organized scripts improve consistency, reduce repetitive commands, and make local development and CI/CD workflows easier to maintain.
