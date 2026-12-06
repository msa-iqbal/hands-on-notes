# Set Up a Node.js API Project

Node.js allows developers to build server-side applications using JavaScript and TypeScript. Its event-driven, non-blocking I/O model makes it suitable for APIs, real-time applications, microservices, and other network-oriented workloads.

This recipe walks through creating a maintainable Node.js API project from scratch. It covers project initialization, TypeScript configuration, environment variables, HTTP server implementation, request handling, error management, logging, testing, and development scripts.

The goal is to establish a clean backend foundation that can later be extended with Express.js, NestJS, authentication, database integration, and other application features.

# 🗁 Prerequisites

Before starting, ensure that you have:

* Basic JavaScript knowledge.
* Familiarity with HTTP requests and responses.
* Basic command-line experience.
* A code editor such as Visual Studio Code.
* Node.js installed.
* npm available.

Verify your installation:

```bash
node --version
npm --version
```

Use a currently supported Node.js LTS release for application development and production deployments.

# 🗁 Understand the Node.js API Architecture

A basic Node.js API receives HTTP requests, processes them, and returns HTTP responses.

```mermaid
flowchart TD
    CLIENT["Client Application"] --> SERVER["Node.js HTTP Server"]
    SERVER --> ROUTER["Request Router"]
    ROUTER --> HANDLER["Request Handler"]
    HANDLER --> SERVICE["Application Logic"]
    SERVICE --> DATA["Data Layer"]
    DATA --> DB[("Database")]
    HANDLER --> RESPONSE["HTTP Response"]
    RESPONSE --> CLIENT
```

The responsibilities are separated as follows:

| Component | Responsibility |
|---|---|
| Client | Sends HTTP requests to the API. |
| HTTP Server | Accepts network connections and manages HTTP communication. |
| Router | Matches request methods and URL paths. |
| Request Handler | Processes matched requests. |
| Service Layer | Contains application and business logic. |
| Data Layer | Handles database operations. |
| Response | Returns status codes, headers, and response data. |

Node.js includes a built-in HTTP module, so a basic API can be created without installing a web framework.

# 🗁 Create the Project Directory

Create a directory for the application:

```bash
mkdir node-api
cd node-api
```

Initialize a Node.js project:

```bash
npm init -y
```

This creates a `package.json` file containing project metadata and dependency information.

A minimal project initially looks like this:

```text
node-api/
└── package.json
```

# 🗁 Configure Package Metadata

Open `package.json` and configure the project:

```json
{
  "name": "node-api",
  "version": "1.0.0",
  "private": true,
  "description": "A maintainable Node.js API application",
  "license": "UNLICENSED"
}
```

Important properties:

| Property | Description |
|---|---|
| `name` | Package or project name. |
| `version` | Application version. |
| `private` | Prevents accidental publication to npm. |
| `description` | Brief project description. |
| `license` | Project licensing information. |

# 🗁 Install Development Dependencies

This recipe uses TypeScript for static typing and a more maintainable application structure.

Install TypeScript and the Node.js type definitions:

```bash
npm install --save-dev typescript @types/node
```

Install `tsx` for running TypeScript directly during development:

```bash
npm install --save-dev tsx
```

Install `dotenv` to load environment variables from a `.env` file:

```bash
npm install dotenv
```

Install a test runner:

```bash
npm install --save-dev vitest
```

Install ESLint and Prettier for code quality and formatting:

```bash
npm install --save-dev eslint @eslint/js typescript-eslint prettier
```

The primary dependencies are:

| Package | Purpose |
|---|---|
| `typescript` | TypeScript compiler. |
| `@types/node` | Type definitions for Node.js APIs. |
| `tsx` | Executes TypeScript files during development. |
| `dotenv` | Loads environment variables from `.env`. |
| `vitest` | Runs automated tests. |
| `eslint` | Identifies potential code-quality problems. |
| `typescript-eslint` | Provides TypeScript support for ESLint. |
| `prettier` | Formats source code consistently. |

# 🗁 Configure TypeScript

Generate a TypeScript configuration file:

```bash
npx tsc --init
```

Replace the generated configuration with a suitable Node.js configuration:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "./src",
    "outDir": "./dist",
    "strict": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true,
    "sourceMap": true,
    "declaration": true,
    "noUncheckedIndexedAccess": true
  },
  "include": ["src/**/*.ts"],
  "exclude": ["node_modules", "dist", "tests"]
}
```

Important compiler options:

| Option | Purpose |
|---|---|
| `target` | Specifies the JavaScript language target. |
| `module` | Uses Node.js-compatible ECMAScript modules. |
| `moduleResolution` | Resolves imports according to Node.js module rules. |
| `rootDir` | Defines the source directory. |
| `outDir` | Defines the compiled output directory. |
| `strict` | Enables strict type checking. |
| `esModuleInterop` | Improves interoperability with CommonJS packages. |
| `sourceMap` | Generates source maps for debugging. |
| `declaration` | Generates TypeScript declaration files. |
| `noUncheckedIndexedAccess` | Adds stricter checks when accessing indexed values. |

# 🗁 Configure ECMAScript Modules

Set the package module type in `package.json`:

```json
{
  "type": "module"
}
```

This enables ECMAScript module syntax:

```typescript
import { createServer } from "node:http";
import { readFile } from "node:fs/promises";
```

Use `.js` extensions in relative imports when compiling TypeScript with NodeNext module resolution:

```typescript
import { getUsers } from "./users.js";
```

TypeScript resolves the source file `users.ts` during compilation and preserves the `.js` import path in the generated JavaScript.

# 🗁 Create the Project Structure

Create the application directories:

```bash
mkdir -p src/config
mkdir -p src/routes
mkdir -p src/controllers
mkdir -p src/services
mkdir -p src/utils
mkdir -p tests
```

Create the initial files:

```bash
touch src/server.ts
touch src/app.ts
touch src/config/env.ts
touch src/routes/index.ts
touch src/controllers/health.controller.ts
touch src/services/health.service.ts
touch src/utils/http-error.ts
touch tests/health.test.ts
touch .env
touch .env.example
touch .gitignore
```

The resulting structure:

```text
node-api/
├── src/
│   ├── config/
│   │   └── env.ts
│   ├── controllers/
│   │   └── health.controller.ts
│   ├── routes/
│   │   └── index.ts
│   ├── services/
│   │   └── health.service.ts
│   ├── utils/
│   │   └── http-error.ts
│   ├── app.ts
│   └── server.ts
├── tests/
│   └── health.test.ts
├── .env
├── .env.example
├── .gitignore
├── package-lock.json
├── package.json
└── tsconfig.json
```

Each directory has a specific responsibility:

| Directory | Responsibility |
|---|---|
| `config/` | Application configuration and environment settings. |
| `controllers/` | HTTP request and response handling. |
| `routes/` | URL and HTTP method mapping. |
| `services/` | Business logic and application operations. |
| `utils/` | Reusable utility functions and shared helpers. |
| `tests/` | Automated tests. |

# 🗁 Configure Environment Variables

Application configuration should not be hardcoded into source files.

Add the following to `.env`:

```env
NODE_ENV=development
HOST=127.0.0.1
PORT=3000
```

Create `.env.example`:

```env
NODE_ENV=development
HOST=127.0.0.1
PORT=3000
```

The example file documents the required environment variables without containing private credentials.

Add the following to `.gitignore`:

```gitignore
node_modules/
dist/
.env
.env.*
!.env.example

coverage/
*.log
.DS_Store
```

The `.env` file should not be committed to source control.

# 🗁 Load and Validate Environment Configuration

Create `src/config/env.ts`:

```typescript
import "dotenv/config";

function getString(name: string, fallback: string): string {
  const value = process.env[name]?.trim();

  return value || fallback;
}

function getPort(name: string, fallback: number): number {
  const value = process.env[name];

  if (!value) {
    return fallback;
  }

  const port = Number(value);

  if (!Number.isInteger(port) || port < 1 || port > 65535) {
    throw new Error(`Invalid port configuration: ${name}`);
  }

  return port;
}

const nodeEnv = getString("NODE_ENV", "development");

if (!["development", "production", "test"].includes(nodeEnv)) {
  throw new Error("NODE_ENV must be development, production, or test");
}

export const env = {
  nodeEnv,
  host: getString("HOST", "127.0.0.1"),
  port: getPort("PORT", 3000),
};
```

This configuration:

* Loads environment variables using `dotenv`.
* Provides sensible defaults.
* Validates the port number.
* Restricts the supported runtime environments.
* Exposes a centralized configuration object.

For production systems, provide environment variables through the deployment platform or secret-management system rather than relying on a committed `.env` file.

# 🗁 Create the Health Service

A health endpoint allows monitoring systems to verify that an application is responding.

Create `src/services/health.service.ts`:

```typescript
export interface HealthStatus {
  status: "ok";
  timestamp: string;
  uptime: number;
}

export function getHealthStatus(): HealthStatus {
  return {
    status: "ok",
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
  };
}
```

The service contains the logic for generating health information.

Keeping this logic outside the controller makes it easier to test and extend.

# 🗁 Create the Health Controller

Create `src/controllers/health.controller.ts`:

```typescript
import type { IncomingMessage, ServerResponse } from "node:http";
import { getHealthStatus } from "../services/health.service.js";

export function healthController(
  _request: IncomingMessage,
  response: ServerResponse,
): void {
  response.writeHead(200, {
    "Content-Type": "application/json; charset=utf-8",
  });

  response.end(JSON.stringify(getHealthStatus()));
}
```

The controller:

* Receives the HTTP request.
* Calls the health service.
* Sets the HTTP response status.
* Returns JSON data.

The underscore in `_request` indicates that the request argument is intentionally unused.

# 🗁 Create the HTTP Router

Create `src/routes/index.ts`:

```typescript
import type { IncomingMessage, ServerResponse } from "node:http";
import { healthController } from "../controllers/health.controller.js";

export function router(
  request: IncomingMessage,
  response: ServerResponse,
): void {
  const method = request.method;
  const url = new URL(request.url ?? "/", "http://localhost");
  const pathname = url.pathname;

  if (method === "GET" && pathname === "/health") {
    healthController(request, response);
    return;
  }

  response.writeHead(404, {
    "Content-Type": "application/json; charset=utf-8",
  });

  response.end(
    JSON.stringify({
      error: {
        message: "Route not found",
      },
    }),
  );
}
```

This simple router matches:

* HTTP method.
* Request pathname.

For example:

| Method | Path | Result |
|---|---|---|
| GET | `/health` | Returns health information. |
| POST | `/health` | Returns 404. |
| GET | `/users` | Returns 404 until a route is implemented. |

This router is suitable for learning and a small framework-free application. Larger applications should use a mature routing framework rather than continually expanding manual route matching.

# 🗁 Create the Application Entry Point

Create `src/app.ts`:

```typescript
import { createServer } from "node:http";
import { router } from "./routes/index.js";

export function createApp() {
  return createServer((request, response) => {
    try {
      router(request, response);
    } catch (error) {
      console.error("Request processing error:", error);

      if (!response.headersSent) {
        response.writeHead(500, {
          "Content-Type": "application/json; charset=utf-8",
        });
      }

      if (!response.writableEnded) {
        response.end(
          JSON.stringify({
            error: {
              message: "Internal server error",
            },
          }),
        );
      }
    }
  });
}
```

The application entry point:

* Creates the HTTP server.
* Registers the request router.
* Catches synchronous request-processing errors.
* Returns a generic internal server error instead of exposing implementation details.

This basic handler does not catch every possible asynchronous failure. As the application grows, asynchronous operations should be handled explicitly and errors should be passed through a centralized error-handling strategy.

# 🗁 Create the Server Entry Point

Create `src/server.ts`:

```typescript
import { createApp } from "./app.js";
import { env } from "./config/env.js";

const server = createApp();

server.listen(env.port, env.host, () => {
  console.log(
    `API server running at http://${env.host}:${env.port}`,
  );
});

function shutdown(signal: string): void {
  console.log(`${signal} received. Shutting down server...`);

  server.close((error) => {
    if (error) {
      console.error("Error during server shutdown:", error);
      process.exitCode = 1;
      return;
    }

    console.log("HTTP server closed.");
  });
}

process.on("SIGINT", () => shutdown("SIGINT"));
process.on("SIGTERM", () => shutdown("SIGTERM"));
```

The server entry point is responsible for starting the HTTP listener and handling termination signals.

Separating `app.ts` from `server.ts` also makes the application easier to test because tests can create the server without automatically starting a listener.

For production applications, graceful shutdown should also close database connections, message queue clients, and other resources. A shutdown timeout should be implemented so that a stuck connection cannot prevent the process from terminating indefinitely.

# 🗁 Configure Package Scripts

Update the `scripts` section in `package.json`:

```json
{
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest",
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}
```

The scripts provide common development operations:

| Command | Purpose |
|---|---|
| `npm run dev` | Starts the development server with automatic restart. |
| `npm run build` | Compiles TypeScript into JavaScript. |
| `npm start` | Runs the compiled production application. |
| `npm run typecheck` | Checks TypeScript without generating output. |
| `npm test` | Runs automated tests. |
| `npm run test:watch` | Runs tests in watch mode. |
| `npm run format` | Formats project files. |
| `npm run format:check` | Checks formatting without modifying files. |

# 🗁 Configure ESLint

Create `eslint.config.js`:

```javascript
import js from "@eslint/js";
import tseslint from "typescript-eslint";

export default tseslint.config(
  {
    ignores: ["dist/**", "node_modules/**", "coverage/**"],
  },
  js.configs.recommended,
  ...tseslint.configs.recommended,
);
```

This provides baseline JavaScript and TypeScript linting.

Add a lint script to `package.json`:

```json
{
  "scripts": {
    "lint": "eslint ."
  }
}
```

# 🗁 Configure Prettier

Create `.prettierrc.json`:

```json
{
  "semi": true,
  "singleQuote": false,
  "trailingComma": "all",
  "printWidth": 80,
  "tabWidth": 2
}
```

Create `.prettierignore`:

```text
node_modules/
dist/
coverage/
package-lock.json
```

Prettier provides consistent formatting across the project.

# 🗁 Write the First Automated Test

Create `tests/health.test.ts`:

```typescript
import { describe, expect, it } from "vitest";
import { getHealthStatus } from "../src/services/health.service.js";

describe("Health service", () => {
  it("returns a healthy application status", () => {
    const result = getHealthStatus();

    expect(result.status).toBe("ok");
    expect(result.timestamp).toBeTruthy();
    expect(typeof result.uptime).toBe("number");
  });
});
```

This test verifies the service output without requiring an HTTP server or database connection.

Run the tests:

```bash
npm test
```

Expected result:

```text
✓ tests/health.test.ts
  ✓ Health service
    ✓ returns a healthy application status
```

The exact output depends on the installed Vitest version.

# 🗁 Run the API in Development Mode

Start the application:

```bash
npm run dev
```

Expected terminal output:

```text
API server running at http://127.0.0.1:3000
```

The development server watches source files and restarts when changes are detected.

# 🗁 Test the API Endpoint

Use `curl` to send an HTTP request:

```bash
curl -i http://127.0.0.1:3000/health
```

Expected response:

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "status": "ok",
  "timestamp": "2026-12-05T10:00:00.000Z",
  "uptime": 12.345
}
```

The timestamp and uptime values will vary.

Test a nonexistent route:

```bash
curl -i http://127.0.0.1:3000/unknown
```

Expected response:

```http
HTTP/1.1 404 Not Found
Content-Type: application/json; charset=utf-8

{
  "error": {
    "message": "Route not found"
  }
}
```

# 🗁 Build the Application

Compile TypeScript:

```bash
npm run build
```

The compiled application is written to `dist/`.

The output structure will resemble:

```text
dist/
├── config/
│   └── env.js
├── controllers/
│   └── health.controller.js
├── routes/
│   └── index.js
├── services/
│   └── health.service.js
├── utils/
│   └── http-error.js
├── app.js
└── server.js
```

Run the compiled application:

```bash
npm start
```

The application now executes JavaScript generated by the TypeScript compiler rather than running TypeScript directly.

# 🗁 Production Build Workflow

A typical production workflow is:

```mermaid
flowchart TD
    A["Source Code"] --> B["Install Dependencies"]
    B --> C["Run Tests"]
    C --> D["Run Type Checking"]
    D --> E["Run Linting"]
    E --> F["Compile TypeScript"]
    F --> G["Deploy dist/ and Production Dependencies"]
    G --> H["Start Node.js Application"]
    H --> I["Monitor Application"]
```

A simple local verification sequence:

```bash
npm ci
npm test
npm run typecheck
npm run lint
npm run format:check
npm run build
```

For deployment, install only production dependencies in the runtime environment when appropriate:

```bash
npm ci --omit=dev
npm start
```

The deployment artifact must contain the compiled `dist/` directory, `package.json`, and the production dependency lockfile. The `.env` file or equivalent runtime configuration must be supplied separately.

# 🗁 Common HTTP Status Codes

An API should return appropriate HTTP status codes.

| Status Code | Meaning | Typical Use |
|---|---|---|
| `200 OK` | Request succeeded. | Successful GET request. |
| `201 Created` | Resource created. | Successful POST request creating a resource. |
| `202 Accepted` | Request accepted for processing. | Asynchronous background operation. |
| `204 No Content` | Request succeeded without a response body. | Successful DELETE operation. |
| `400 Bad Request` | Invalid request. | Malformed or invalid input. |
| `401 Unauthorized` | Authentication required or invalid. | Missing or invalid credentials. |
| `403 Forbidden` | Access is not permitted. | Authenticated user lacks permission. |
| `404 Not Found` | Resource or route does not exist. | Unknown endpoint or resource. |
| `409 Conflict` | Request conflicts with current state. | Duplicate resource or conflicting update. |
| `422 Unprocessable Content` | Request content cannot be processed. | Semantically invalid data. |
| `429 Too Many Requests` | Rate limit exceeded. | Excessive API requests. |
| `500 Internal Server Error` | Unexpected server failure. | Unhandled application error. |
| `503 Service Unavailable` | Service temporarily unavailable. | Maintenance or unavailable dependency. |

Choose response codes based on the actual outcome of the operation.

# 🗁 Add a Reusable HTTP Error Class

As the API grows, centralized error handling becomes increasingly important.

Create `src/utils/http-error.ts`:

```typescript
export class HttpError extends Error {
  constructor(
    public readonly statusCode: number,
    message: string,
  ) {
    super(message);

    this.name = "HttpError";
  }
}
```

This class allows application code to represent expected HTTP errors explicitly.

For example:

```typescript
import { HttpError } from "./http-error.js";

throw new HttpError(404, "User not found");
```

The current basic application handler returns a generic 500 response. In a larger application, introduce a centralized error middleware or error-response function that recognizes `HttpError`, maps unexpected errors to 500, and logs internal details safely.

# 🗁 API Response Design

Use a consistent response structure across endpoints.

Successful response:

```json
{
  "data": {
    "id": 1,
    "name": "Example User"
  }
}
```

Error response:

```json
{
  "error": {
    "message": "User not found"
  }
}
```

For validation errors, include structured details where useful:

```json
{
  "error": {
    "message": "Validation failed",
    "details": [
      {
        "field": "email",
        "message": "A valid email address is required"
      }
    ]
  }
}
```

Avoid returning stack traces, database errors, internal file paths, or secret values to API consumers.

# 🗁 Troubleshooting

**Node.js command not found**

Check whether Node.js is installed and available in the system PATH:

```bash
node --version
npm --version
```

Install a supported Node.js release if the commands are unavailable.

**TypeScript compilation errors**

Run:

```bash
npm run typecheck
```

Review the reported source file, line number, and type mismatch. Ensure that TypeScript configuration and import paths are compatible with NodeNext module resolution.

**Cannot find module errors**

Verify that:

* The package is installed.
* The import path is correct.
* Relative imports use `.js` extensions with the configured NodeNext module system.
* The generated JavaScript files exist after compilation.

**Port already in use**

Inspect the process listening on port 3000:

```bash
sudo ss -ltnp 'sport = :3000'
```

Stop the conflicting process or select another port in `.env`.

**Environment variables are not loading**

Check that:

* `.env` is located in the project root.
* `dotenv/config` is imported before environment values are read.
* Variable names match the configuration code.
* The runtime environment supplies the expected values.

**The production application cannot start**

Verify that:

* `npm run build` completed successfully.
* The `dist/` directory is present.
* Production dependencies are installed.
* Runtime environment variables are configured.
* The deployed Node.js version supports the application's runtime features.

# 🗁 Production Readiness Checklist

Before deploying the application, verify the following:

* [ ] A supported Node.js LTS version is selected.
* [ ] TypeScript strict mode is enabled.
* [ ] Environment variables are validated.
* [ ] Secrets are excluded from source control.
* [ ] HTTP status codes are appropriate.
* [ ] Errors are handled without exposing internal details.
* [ ] Automated tests are passing.
* [ ] Type checking is passing.
* [ ] Linting and formatting checks are passing.
* [ ] The production build completes successfully.
* [ ] Graceful shutdown is implemented.
* [ ] Logging and monitoring are configured.
* [ ] Request size limits and appropriate security controls are planned.
* [ ] HTTPS is configured at the production deployment boundary.
* [ ] Database and external-service connections are managed safely.

# 🗁 Final Project Structure

After completing the recipe, the project should look like this:

```text
node-api/
├── src/
│   ├── config/
│   │   └── env.ts
│   ├── controllers/
│   │   └── health.controller.ts
│   ├── routes/
│   │   └── index.ts
│   ├── services/
│   │   └── health.service.ts
│   ├── utils/
│   │   └── http-error.ts
│   ├── app.ts
│   └── server.ts
├── tests/
│   └── health.test.ts
├── dist/
├── .env
├── .env.example
├── .gitignore
├── .prettierignore
├── .prettierrc.json
├── eslint.config.js
├── package-lock.json
├── package.json
└── tsconfig.json
```

# 🗁 Key Takeaways

* Node.js provides built-in HTTP capabilities for creating API servers without a framework.
* TypeScript improves maintainability through static typing and compiler checks.
* A clear separation between controllers, services, routes, and configuration makes applications easier to extend.
* Environment variables keep deployment-specific configuration outside source code.
* Automated tests, linting, and type checking help maintain code quality.
* Production applications require deliberate error handling, graceful shutdown, logging, monitoring, and security controls.

This project provides a foundation for building backend APIs. The next recipe introduces Express.js, which simplifies routing, middleware management, request processing, and error handling.
