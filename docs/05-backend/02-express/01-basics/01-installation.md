# Express.js Installation

Express.js is a Node.js web framework distributed through npm.

Before building an Express application, you need a working Node.js environment, a package manager, and a properly initialized project.

This document covers installing Express, configuring an ESM project, understanding dependencies, and preparing a development environment.

# 🗁 Prerequisites

Before installing Express, make sure you have:

* Node.js installed.
* npm installed.
* A terminal or command-line interface.
* A code editor.
* Basic knowledge of JavaScript and Node.js.

Check your Node.js version:

```bash
node --version
```

Check your npm version:

```bash
npm --version
```

Express 5 requires Node.js 18 or newer.

Using a supported Node.js LTS release is recommended for new projects.

# 🗁 Creating a Project Directory

Create a directory for your Express application:

```bash
mkdir express-app
```

Navigate into the directory:

```bash
cd express-app
```

The directory will contain the application source code, dependencies, and configuration files.

# 🗁 Initializing an npm Project

Initialize the project using npm:

```bash
npm init
```

This command starts an interactive setup process.

It asks for information such as:

* Package name.
* Version.
* Description.
* Entry point.
* Test command.
* Repository information.
* License.

To generate a default `package.json` without answering each question, use:

```bash
npm init -y
```

This creates a `package.json` file.

Example:

```json
{
  "name": "express-app",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
```

The `package.json` file stores project metadata, dependencies, scripts, and package configuration.

# 🗁 Installing Express

Install Express using npm:

```bash
npm install express
```

This command:

* Downloads Express.
* Installs its required dependencies.
* Creates or updates the `node_modules/` directory.
* Adds Express to the project's `dependencies`.
* Updates the package lockfile.

After installation, the project may look like this:

```text
express-app/
│
├── node_modules/
│
├── package.json
└── package-lock.json
```

The `package.json` dependency section will contain an Express version range.

Example:

```json
{
  "dependencies": {
    "express": "^5.1.0"
  }
}
```

The version shown is illustrative. Your installed version may differ.

# 🗁 Understanding package.json

The `package.json` file describes the Node.js project.

Example:

```json
{
  "name": "express-app",
  "version": "1.0.0",
  "description": "An Express.js application",
  "type": "module",
  "scripts": {
    "start": "node src/server.js",
    "dev": "node --watch src/server.js"
  },
  "dependencies": {
    "express": "^5.1.0"
  }
}
```

Important properties:

| Property | Purpose |
| --- | --- |
| `name` | Project package name |
| `version` | Project version |
| `description` | Project description |
| `type` | Determines how `.js` files are interpreted |
| `scripts` | Defines executable npm commands |
| `dependencies` | Packages required by the application |
| `devDependencies` | Packages used primarily during development |

The `"type": "module"` property enables ECMAScript module syntax in `.js` files within the package scope.

For example:

```javascript
import express from "express";
```

Without ESM configuration, Node.js normally interprets `.js` files as CommonJS unless another applicable configuration determines otherwise.

# 🗁 Understanding package-lock.json

npm creates a `package-lock.json` file when dependencies are installed.

It records the resolved dependency tree, including package versions and other installation metadata.

Its purpose includes:

* Reproducing dependency installations.
* Recording exact resolved package versions.
* Maintaining dependency consistency.
* Supporting reliable deployments.
* Recording dependency integrity information.

For example:

```text
express-app/
│
├── node_modules/
├── package.json
└── package-lock.json
```

Commit `package-lock.json` to version control for application projects.

Do not manually edit the lockfile unless you understand the consequences.

# 🗁 Understanding node_modules

The `node_modules/` directory contains installed packages and their dependencies.

After installing Express, npm places Express and its required packages inside this directory.

Example:

```text
node_modules/
│
├── express/
├── accepts/
├── body-parser/
├── cookie/
├── debug/
├── finalhandler/
├── fresh/
└── ...
```

The exact contents depend on the installed Express version and dependency tree.

Do not normally commit `node_modules/` to Git.

Instead, commit `package.json` and the lockfile, then install dependencies in another environment.

# 🗁 Installing Development Dependencies

Some packages are needed only during development.

Install a development dependency using:

```bash
npm install --save-dev nodemon
```

This adds `nodemon` to `devDependencies`.

`nodemon` automatically restarts a Node.js application when files change.

Update the scripts:

```json
{
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js"
  }
}
```

Start the development server:

```bash
npm run dev
```

Another option is Node.js's built-in watch mode:

```bash
node --watch src/server.js
```

For a project that does not require additional restart features, the built-in watch mode avoids installing another dependency.

# 🗁 Configuring an Express Project with ESM

This curriculum uses ES modules for modern Node.js examples.

Configure `package.json`:

```json
{
  "name": "express-app",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node src/server.js",
    "dev": "node --watch src/server.js"
  },
  "dependencies": {
    "express": "^5.1.0"
  }
}
```

Create the source directory:

```bash
mkdir src
```

Create the server file:

```text
express-app/
│
├── src/
│   └── server.js
│
├── package.json
└── package-lock.json
```

# 🗁 Creating a Basic Express Application

Open `src/server.js`:

```javascript
import express from "express";

const app = express();

app.get("/", (request, response) => {
  response.send("Hello from Express.js");
});

app.listen(3000, () => {
  console.log("Server running at http://localhost:3000");
});
```

This creates a basic Express application.

The application:

* Imports Express.
* Creates an Express application instance.
* Defines a GET route.
* Sends a response.
* Starts an HTTP server on port `3000`.

# 🗁 Running the Express Application

Start the application in development mode:

```bash
npm run dev
```

Or run it directly:

```bash
npm start
```

Expected terminal output:

```text
Server running at http://localhost:3000
```

Open the following URL in a browser:

```text
http://localhost:3000
```

Expected response:

```text
Hello from Express.js
```

You can also test the endpoint using curl:

```bash
curl http://localhost:3000
```

# 🗁 Installing Additional Express Packages

Express applications commonly use additional packages for specific functionality.

Install multiple packages:

```bash
npm install cors helmet morgan dotenv
```

Their purposes:

| Package | Purpose |
| --- | --- |
| `cors` | Configures cross-origin resource sharing |
| `helmet` | Sets security-related HTTP headers |
| `morgan` | Logs HTTP requests |
| `dotenv` | Loads environment variables from a `.env` file |

Example application:

```javascript
import express from "express";
import cors from "cors";
import helmet from "helmet";
import morgan from "morgan";
import "dotenv/config";

const app = express();

app.use(helmet());
app.use(cors());
app.use(morgan("dev"));
app.use(express.json());

const PORT = process.env.PORT || 3000;

app.get("/", (request, response) => {
  response.json({
    message: "Express application is running",
  });
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

For production applications, configure CORS with the specific origins and methods the application actually needs rather than automatically allowing every origin.

# 🗁 Understanding Environment Variables

Environment variables allow application configuration to be separated from source code.

Example `.env` file:

```env
PORT=3000
NODE_ENV=development
```

Load the variables using:

```javascript
import "dotenv/config";

console.log(process.env.PORT);
```

Alternatively, recent Node.js releases support loading environment files directly:

```bash
node --env-file=.env src/server.js
```

Do not commit sensitive `.env` files to version control.

Add them to `.gitignore`:

```gitignore
node_modules/
.env
```

A production deployment should provide configuration through its environment or secret-management system.

# 🗁 Understanding Express Installation Commands

Useful npm commands for Express development:

| Command | Purpose |
| --- | --- |
| `npm init -y` | Initializes a project |
| `npm install express` | Installs Express |
| `npm install cors` | Installs CORS middleware |
| `npm install --save-dev nodemon` | Installs Nodemon as a development dependency |
| `npm uninstall express` | Removes Express |
| `npm update` | Updates dependencies within allowed version ranges |
| `npm list express` | Displays the installed Express package |
| `npm ls --depth=0` | Lists top-level installed dependencies |
| `npm ci` | Installs dependencies from the lockfile in a clean, reproducible manner |

For automated deployments and clean CI environments, `npm ci` is generally preferable when a valid npm lockfile is committed.

# 🗁 Understanding CommonJS Installation

Express also works with CommonJS projects.

A CommonJS project does not need `"type": "module"`.

Example:

```javascript
const express = require("express");

const app = express();

app.get("/", (request, response) => {
  response.send("Hello from Express.js");
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

Save the file as `server.js` in a CommonJS package.

Run it:

```bash
node server.js
```

Both CommonJS and ESM are supported. Choose the module system that matches the project configuration and dependencies.

# 🗁 Common Installation Problems

**Node.js version is too old**

Express 5 requires Node.js 18 or newer.

Check the installed version:

```bash
node --version
```

Install a supported Node.js release if necessary.

**Express module not found**

Example error:

```text
Error [ERR_MODULE_NOT_FOUND]: Cannot find package 'express'
```

Install the dependency:

```bash
npm install express
```

Run the command from the correct project directory.

**Cannot use import statement outside a module**

Node.js may be interpreting the file as CommonJS.

Add this to `package.json`:

```json
{
  "type": "module"
}
```

Alternatively, use the `.mjs` extension for an ES module file.

**Port already in use**

Example error:

```text
Error: listen EADDRINUSE: address already in use
```

Another process is already listening on the selected port.

Choose another port or stop the process using the existing port.

**Missing npm script**

Example:

```text
npm error Missing script: "dev"
```

Add a `dev` script to `package.json`:

```json
{
  "scripts": {
    "dev": "node --watch src/server.js"
  }
}
```

**Dependency installation problems**

Try a clean installation from the lockfile:

```bash
npm ci
```

This removes the existing `node_modules/` directory and installs the dependency tree recorded in `package-lock.json`.

# 🗁 Recommended Project Structure

After completing the installation, the project can look like this:

```text
express-app/
│
├── node_modules/
│
├── src/
│   ├── app.js
│   └── server.js
│
├── .env
├── .gitignore
├── package.json
└── package-lock.json
```

A common separation is:

* `app.js` configures Express, middleware, and routes.
* `server.js` starts the HTTP server and manages its lifecycle.
* `.env` contains local environment configuration.
* `.gitignore` excludes files that should not be committed.
* `package.json` defines dependencies and scripts.
* `package-lock.json` records the resolved dependency tree.

This structure provides a useful starting point for larger applications.

# 🗁 Best Practices

* Use a supported Node.js LTS release.
* Use Express 5 for new projects unless compatibility requirements dictate otherwise.
* Keep `package.json` and `package-lock.json` under version control.
* Do not commit `node_modules/`.
* Use ESM or CommonJS consistently within the project.
* Separate development and production scripts.
* Use environment variables for configuration.
* Keep secrets out of source code and version control.
* Install only the dependencies the application needs.
* Use `npm ci` in reproducible deployment environments.
* Keep Express and its dependencies updated.
* Use a structured project layout as the application grows.

# 🗁 Practical Exercises

* Install Node.js and verify the installed version.
* Create an `express-app` directory.
* Initialize an npm project.
* Install Express.
* Inspect the generated `package.json`.
* Understand the purpose of `package-lock.json`.
* Configure the project to use ESM.
* Create a `src/server.js` file.
* Build a basic Express application.
* Start the application using an npm script.
* Test the server using a browser and curl.
* Install Nodemon as a development dependency.
* Configure Node.js watch mode.
* Install Helmet, CORS, and Morgan.
* Configure a `.env` file.
* Add `.env` and `node_modules/` to `.gitignore`.
* Create a separate `app.js` and `server.js`.
* Reinstall dependencies using `npm ci`.

# 🗁 Key Takeaways

* Express is installed through npm.
* `npm init -y` creates a default project configuration.
* `npm install express` installs Express and its dependencies.
* `package.json` stores project metadata, scripts, and dependencies.
* `package-lock.json` records the resolved dependency tree.
* `node_modules/` contains installed packages.
* Development dependencies are installed separately from runtime dependencies.
* ESM projects can use `"type": "module"`.
* Express applications can also use CommonJS.
* Environment variables help separate configuration from application code.
* Node.js watch mode and Nodemon can automatically restart a development server.
* A clean installation can be performed using `npm ci`.
