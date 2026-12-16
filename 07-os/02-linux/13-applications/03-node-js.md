# Node.js on Linux

Node.js is a JavaScript runtime that allows developers to execute JavaScript outside a web browser.

It is widely used for backend development, REST APIs, command-line tools, automation, build systems, real-time applications, and full-stack web development.

On Linux, Node.js can be installed through distribution repositories, official binary distributions, version managers, or third-party package repositories.

For development environments, a version manager such as NVM is particularly useful because it allows multiple Node.js versions to coexist and makes switching between projects easier.

# 🗁 What Is Node.js?

Node.js is an open-source, cross-platform JavaScript runtime built on Google's V8 JavaScript engine.

It provides an environment for executing JavaScript applications without requiring a browser.

Common use cases include:

* Backend applications.
* REST and GraphQL APIs.
* Real-time applications.
* Command-line utilities.
* Development tooling.
* Frontend build systems.
* Automation scripts.
* Server-side rendering.
* Microservices.

Official website:

<https://nodejs.org/>

# 🗁 Node.js Architecture

Node.js uses the V8 JavaScript engine to execute JavaScript and an event-driven architecture to handle asynchronous operations.

Important components include:

| Component | Responsibility |
| --- | --- |
| V8 | Executes JavaScript |
| libuv | Provides asynchronous I/O and the event loop |
| Event Loop | Coordinates asynchronous callbacks and tasks |
| Node.js APIs | Provide filesystem, networking, process, and other capabilities |
| npm | Installs and manages JavaScript packages |

Simplified architecture:

```mermaid
flowchart TD
    A["JavaScript Application"] --> B["Node.js Runtime"]
    B --> C["V8 Engine"]
    B --> D["Node.js APIs"]
    D --> E["libuv"]
    E --> F["Event Loop"]
    E --> G["Thread Pool"]
    E --> H["Operating System"]
    C --> I["JavaScript Execution"]
    F --> J["Callbacks and Async Operations"]
```

Node.js is not simply a JavaScript engine. It combines V8 with runtime APIs and supporting infrastructure.

# 🗁 Node.js Versions

Node.js releases are published in different release lines.

Important categories:

* **Current:** The newest active feature release line.
* **LTS:** Long-term support releases intended for production stability.
* **Maintenance LTS:** Older LTS lines receiving maintenance updates.
* **End of Life:** Releases that no longer receive official maintenance.

For new development, prefer an actively supported LTS release unless a project requires another version.

Check official release information:

<https://nodejs.org/en/about/previous-releases>

# 🗁 Check Existing Node.js Installation

Before installing Node.js, check whether it is already available.

Check Node.js:

```bash
node --version
```

Check npm:

```bash
npm --version
```

Check the executable locations:

```bash
command -v node
command -v npm
```

Check the installed Node.js binary:

```bash
which node
```

If the commands are unavailable, Node.js may not be installed or may not be included in your `PATH`.

# 🗁 Why is NVM more suitable than APT for installing Node.js?

Both methods work, but **NVM is more suitable for professional JavaScript and Node.js development.**

### 🖆 NVM vs APT

| Feature                   | NVM          | APT                          |
| ------------------------- | ------------ | ---------------------------- |
| Installation scope        | User-level   | System-wide                  |
| Multiple Node.js versions | Yes          | Not easily                   |
| Switch Node.js versions   | Yes          | No                           |
| Version management        | Excellent    | Limited                      |
| Root privileges           | Not required | Required                     |
| Project compatibility     | Excellent    | Depends on installed version |
| Developer friendly        | Recommended  | Basic                        |

### 🖆 Why Choose NVM?

Suppose you work on three different projects:

```text
Project A → Node.js 20
Project B → Node.js 22
Project C → Node.js 24
```

With NVM, you can easily switch between versions:

```bash
nvm install 20
nvm install 22
nvm install 24

nvm use 20
nvm use 22
nvm use 24
```

You can also set a default version:

```bash
nvm alias default 24
```

APT does not provide this flexibility.

# 🗁 Installing Node.js Through Ubuntu APT (Not Recommended)

### 🖆 Install Node.js via APT

Ubuntu provides Node.js packages through its configured repositories.

Update package information:

```bash
sudo apt update
```

Inspect the available package version:

```bash
apt policy nodejs
```

Install Node.js and npm:

```bash
sudo apt install nodejs npm
```

Verify the installation:

```bash
node --version
npm --version
```

This method is straightforward, but the repository version may be older than the version required by a modern JavaScript project.

### 🖆 Remove Node.js via APT

**Step 1: Remove Node.js and npm**

```bash
sudo apt purge -y nodejs npm
```

**Step 2: Remove unused dependencies**

```bash
sudo apt autoremove -y
```

**Verify removal**

```bash
node --version
npm --version
```

Both should report `command not found` if no other installation is available.

# 🗁 Installing Node.js Using NVM (Highly Recommended)

NVM stands for Node Version Manager.

It allows developers to:

* Install multiple Node.js versions.
* Switch between Node.js versions.
* Set a default version.
* Install the latest supported LTS release.
* Test applications against different runtime versions.
* Manage Node.js versions without replacing system packages.

Official repository:

<https://github.com/nvm-sh/nvm>

For most development environments, NVM is a convenient way to manage Node.js.

### 🖆 Install NVM

Install the dependencies:

```bash
sudo apt update
sudo apt install curl git
```

Download the official NVM installation script from its repository.

A typical installation command is:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
```

The installation script adds NVM initialization to a supported shell configuration file.

Reload your shell configuration:

```bash
source ~/.bashrc
```

Check whether NVM is available:

```bash
command -v nvm
```

If you use Zsh, reload its configuration instead:

```bash
source ~/.zshrc
```

NVM is a shell function, so checking it with `command -v` is more appropriate than using `which`.

### 🖆 Install Node.js LTS

Install the latest LTS release recognized by NVM:

```bash
nvm install --lts
```

Set the LTS release as the default:

```bash
nvm alias default 'lts/*'
```

Activate the LTS release:

```bash
nvm use --lts
```

Verify Node.js:

```bash
node --version
```

Verify npm:

```bash
npm --version
```

### 🖆 Install a Specific Node.js Version

You can install a particular Node.js release when a project requires it.

For example:

```bash
nvm install 22
```

Activate it:

```bash
nvm use 22
```

Check the active version:

```bash
node --version
```

You can also install a specific patch version:

```bash
nvm install 22.14.0
```

Use a version that is still supported and compatible with your project.

### 🖆 List Installed Node.js Versions

Show all versions installed through NVM:

```bash
nvm ls
```

Show available Node.js versions:

```bash
nvm ls-remote
```

Show available LTS releases:

```bash
nvm ls-remote --lts
```

### 🖆 Switch Between Node.js Versions

Switch to Node.js 22:

```bash
nvm use 22
```

Switch to the latest LTS release:

```bash
nvm use --lts
```

Set a default version:

```bash
nvm alias default 22
```

Display the active version:

```bash
node --version
```

The active version is determined by the current shell environment.

# 🗁 Use a Project-Specific Node.js Version

A project can specify the expected Node.js version using an `.nvmrc` file.

Create the file:

```bash
echo "22" > .nvmrc
```

Install the specified version if necessary:

```bash
nvm install
```

Activate the project version:

```bash
nvm use
```

This makes it easier to maintain consistent runtime versions across development environments.

For team projects, document the supported Node.js version and keep the `.nvmrc` file aligned with the project's requirements.

# 🗁 npm Package Manager

npm is the default package manager distributed with Node.js.

It manages JavaScript dependencies, project scripts, package metadata, and package publishing.

Check the npm version:

```bash
npm --version
```

Display npm configuration:

```bash
npm config list
```

Check the global package directory:

```bash
npm root -g
```

Check the npm cache directory:

```bash
npm config get cache
```

# 🗁 Create a Node.js Project

Create a project directory:

```bash
mkdir node-demo
cd node-demo
```

Initialize a project:

```bash
npm init -y
```

This generates a `package.json` file.

Example structure:

```text
node-demo/
├── package.json
└── index.js
```

The `package.json` file describes project metadata, scripts, dependencies, and other configuration.

# 🗁 Create Your First Node.js Application

Create the application file:

```bash
nano index.js
```

Add:

```javascript
console.log("Hello from Node.js on Linux!");
```

Run the application:

```bash
node index.js
```

Expected output:

```text
Hello from Node.js on Linux!
```

# 🗁 Understanding package.json

The `package.json` file is central to Node.js project management.

Example:

```json
{
  "name": "node-demo",
  "version": "1.0.0",
  "description": "A simple Node.js project",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "dev": "node --watch index.js"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
```

Important fields:

| Field | Purpose |
| --- | --- |
| name | Project package name |
| version | Project version |
| description | Project description |
| main | Package entry point |
| scripts | Custom executable commands |
| dependencies | Production dependencies |
| devDependencies | Development dependencies |
| engines | Runtime compatibility requirements |
| type | JavaScript module system configuration |

# 🗁 Install npm Packages

Install a production dependency:

```bash
npm install express
```

This adds Express to the project's dependencies.

Install a development dependency:

```bash
npm install --save-dev nodemon
```

Development dependencies are intended for development and testing workflows.

Install all dependencies declared in `package.json`:

```bash
npm install
```

Install dependencies according to the lockfile in a reproducible environment:

```bash
npm ci
```

`npm ci` requires a compatible lockfile and removes the existing `node_modules` directory before installing dependencies.

# 🗁 Global npm Packages

Global packages are useful for command-line tools that should be available across projects.

Install a global package:

```bash
npm install -g typescript
```

Check the installed version:

```bash
tsc --version
```

List global packages:

```bash
npm list -g --depth=0
```

When using NVM, global packages are associated with the active Node.js installation. Installing another Node.js version may require installing those tools again.

# 🗁 npm Scripts

You can define commands inside the `scripts` section of `package.json`.

Example:

```json
{
  "scripts": {
    "start": "node index.js",
    "dev": "node --watch index.js",
    "test": "node --test"
  }
}
```

Run the start script:

```bash
npm start
```

Run the development script:

```bash
npm run dev
```

Run tests:

```bash
npm test
```

npm automatically adds the project's local `node_modules/.bin` directory to the script execution path.

# 🗁 Node.js Environment Variables

Environment variables allow applications to receive configuration without hardcoding values.

Set a variable for one command:

```bash
NODE_ENV=development node index.js
```

Read an environment variable in Node.js:

```javascript
console.log(process.env.NODE_ENV);
```

Set a variable for the current shell session:

```bash
export NODE_ENV=production
```

Inspect it:

```bash
echo "$NODE_ENV"
```

Remove it:

```bash
unset NODE_ENV
```

For projects requiring many configuration values, an environment file can be used with a suitable library or Node.js's supported environment-file functionality.

Do not commit passwords, API tokens, or private credentials to Git repositories.

# 🗁 Node.js Module Systems

Node.js supports two major JavaScript module systems.

**CommonJS**

CommonJS uses `require()` and `module.exports`.

Example:

```javascript
const path = require("node:path");

console.log(path.basename("/home/user/project/index.js"));
```

**ECMAScript Modules**

ECMAScript Modules use `import` and `export`.

Example:

```javascript
import path from "node:path";

console.log(path.basename("/home/user/project/index.js"));
```

To use ECMAScript Modules consistently, configure the project with:

```json
{
  "type": "module"
}
```

Alternatively, use the `.mjs` extension for ES modules and `.cjs` for CommonJS files when needed.

# 🗁 Node.js Development Tools

Useful tools for Node.js development include:

| Tool | Purpose |
| --- | --- |
| npm | Package management |
| npx | Execute package binaries |
| TypeScript | Static typing for JavaScript |
| ESLint | Code linting |
| Prettier | Code formatting |
| Jest | JavaScript testing |
| Vitest | Modern test runner |
| Nodemon | Development process monitoring |
| Express | Web application framework |
| Fastify | High-performance web framework |

Install tools according to the requirements of each project.

# 🗁 Run a Simple HTTP Server

Node.js includes a built-in HTTP module.

Create `server.js`:

```javascript
import { createServer } from "node:http";

const server = createServer((request, response) => {
  response.writeHead(200, {
    "Content-Type": "text/plain"
  });

  response.end("Hello from Node.js server!");
});

server.listen(3000, "127.0.0.1", () => {
  console.log("Server running at http://127.0.0.1:3000");
});
```

If the project uses ECMAScript Modules, configure `"type": "module"` in `package.json`.

Start the server:

```bash
node server.js
```

Test it from another terminal:

```bash
curl http://127.0.0.1:3000
```

Stop the server with `Ctrl + C`.

# 🗁 Node.js Process Management

Node.js applications can run as foreground processes, background processes, or managed services.

Find Node.js processes:

```bash
pgrep -a node
```

Inspect processes:

```bash
ps aux | grep node
```

For production process management, tools such as systemd or PM2 can be used depending on the deployment architecture.

PM2 is a process manager designed for Node.js applications.

Official website:

<https://pm2.keymetrics.io/>

Install PM2 globally:

```bash
npm install -g pm2
```

Start an application:

```bash
pm2 start server.js --name node-server
```

List managed applications:

```bash
pm2 list
```

View logs:

```bash
pm2 logs node-server
```

Stop an application:

```bash
pm2 stop node-server
```

Remove an application from PM2:

```bash
pm2 delete node-server
```

For production deployments, configure process startup and environment variables deliberately.

# 🗁 Node.js Troubleshooting

**Problem: node command not found**

Check whether Node.js is installed:

```bash
command -v node
```

If you use NVM, load its shell configuration:

```bash
source ~/.bashrc
```

Check NVM:

```bash
command -v nvm
```

Activate an installed version:

```bash
nvm use --lts
```

**Problem: npm command not found**

Check the active Node.js installation:

```bash
node --version
npm --version
```

If you use NVM, reinstall or activate the intended Node.js version through NVM.

**Problem: Permission denied during npm installation**

Avoid solving npm permission problems by routinely running global npm commands with `sudo`.

If you use NVM, global packages are installed inside the managed Node.js environment.

Check the global package prefix:

```bash
npm config get prefix
```

**Problem: Wrong Node.js version**

Check the active version:

```bash
node --version
```

Inspect installed versions:

```bash
nvm ls
```

Switch to the required version:

```bash
nvm use 22
```

**Problem: Dependency installation fails**

Inspect the project files:

```bash
ls -la
```

Check the package manager version:

```bash
npm --version
```

Check dependency metadata:

```bash
cat package.json
```

For a reproducible installation, use:

```bash
npm ci
```

Only remove and regenerate lockfiles when you understand the impact on dependency resolution.

**Problem: Port already in use**

Inspect the process listening on port 3000:

```bash
sudo ss -ltnp | grep ':3000'
```

Stop the application using its normal process-management mechanism or configure your server to use another available port.

# 🗁 Uninstalling Node.js

The removal procedure depends on the installation method.

**Remove a Node.js version managed by NVM**

List installed versions:

```bash
nvm ls
```

Remove a specific version:

```bash
nvm uninstall 22
```

Replace `22` with the actual version identifier.

**Remove Ubuntu APT packages**

If Node.js was installed through APT:

```bash
sudo apt remove nodejs npm
```

Remove unused dependencies when appropriate:

```bash
sudo apt autoremove
```

Do not mix APT-managed Node.js installations with NVM installations without understanding which executable is active.

# 🗁 Node.js Best Practices

* Use an actively supported Node.js release.
* Prefer LTS for most production projects.
* Use NVM for development environments requiring multiple versions.
* Keep `.nvmrc` aligned with project requirements.
* Commit `package.json` and the appropriate lockfile.
* Use `npm ci` in reproducible CI environments.
* Avoid unnecessary global dependencies.
* Keep secrets out of source code and Git repositories.
* Use explicit environment configuration.
* Keep dependencies updated.
* Test Node.js version upgrades before production deployment.
* Avoid using `sudo` to install project dependencies.
* Use process managers or service managers for production workloads.

# 🗁 Practical Exercises

**Exercise: Install Node.js using NVM**

1. Install NVM.
2. Reload your shell.
3. Install the latest LTS release.
4. Verify Node.js and npm versions.
5. Set the default Node.js version.

**Exercise: Manage multiple Node.js versions**

1. Install Node.js 22.
2. Install another supported Node.js release.
3. Switch between the installed versions.
4. Inspect the active version.
5. Create an `.nvmrc` file.
6. Activate the project-specific version.

**Exercise: Build a simple Node.js application**

1. Create a project directory.
2. Initialize `package.json`.
3. Create an `index.js` file.
4. Print a message using `console.log()`.
5. Add a start script.
6. Run the application through npm.

**Exercise: Create an HTTP server**

1. Create `server.js`.
2. Import Node.js's HTTP module.
3. Create an HTTP server.
4. Listen on port 3000.
5. Test it using `curl`.
6. Stop the server and inspect its process.

# 🗁 Knowledge Check

1. What is Node.js?
2. Which JavaScript engine does Node.js use?
3. What is the responsibility of libuv?
4. What is the difference between Node.js and npm?
5. Why is NVM useful for developers?
6. What is the purpose of an `.nvmrc` file?
7. What is the difference between `npm install` and `npm ci`?
8. How do CommonJS and ECMAScript Modules differ?
9. Why should production applications use actively supported Node.js versions?
10. Why should global npm installation permissions be configured instead of routinely using `sudo`?

# 🗁 Key Takeaways

* Node.js executes JavaScript outside web browsers.
* V8 executes JavaScript, while libuv provides asynchronous I/O infrastructure.
* NVM simplifies installing and switching between Node.js versions.
* npm manages project dependencies, scripts, and packages.
* `package.json` and lockfiles help maintain consistent project environments.
* Node.js supports both CommonJS and ECMAScript Modules.
* Linux provides several options for running and managing Node.js applications.
* Use supported runtime versions and reproducible dependency installation practices.

# 🗁 Further Reading

* Node.js Official Website: <https://nodejs.org/>
* Node.js Documentation: <https://nodejs.org/docs/latest/api/>
* Node.js Release Schedule: <https://nodejs.org/en/about/previous-releases>
* NVM GitHub Repository: <https://github.com/nvm-sh/nvm>
* npm Documentation: <https://docs.npmjs.com/>
* Express Documentation: <https://expressjs.com/>
* TypeScript Documentation: <https://www.typescriptlang.org/docs/>
* PM2 Documentation: <https://pm2.keymetrics.io/docs/>
