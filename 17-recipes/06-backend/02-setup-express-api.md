# Set Up an Express.js API

Express.js is a lightweight web framework for Node.js that simplifies HTTP routing, middleware management, request processing, and response handling.

It provides a flexible foundation for building REST APIs and backend services without requiring a rigid application architecture.

This recipe covers creating an Express.js API using TypeScript, configuring middleware, organizing routes and controllers, implementing service layers, validating requests, handling errors, and testing endpoints.

# 🗁 Prerequisites

Before starting, ensure that you have:

* Node.js installed.
* npm available.
* Basic JavaScript and TypeScript knowledge.
* Familiarity with HTTP methods and status codes.
* Basic understanding of REST API principles.
* Familiarity with JSON and environment variables.

Verify your installation:

```bash
node --version
npm --version
```

# 🗁 Understand Express.js Architecture

Express receives incoming HTTP requests and processes them through a sequence of middleware functions and route handlers.

```mermaid
flowchart TD
    CLIENT["Client Application"] --> SERVER["Express Application"]
    SERVER --> MW1["Request Logging Middleware"]
    MW1 --> MW2["JSON Parsing Middleware"]
    MW2 --> MW3["Security Middleware"]
    MW3 --> ROUTER["Route Matching"]
    ROUTER --> AUTH["Authentication Middleware"]
    AUTH --> CTRL["Controller"]
    CTRL --> SERVICE["Service Layer"]
    SERVICE --> DB[("Database")]
    CTRL --> RESPONSE["HTTP Response"]
    RESPONSE --> CLIENT
```

The main components are:

| Component | Responsibility |
|---|---|
| Express application | Configures and manages the API. |
| Middleware | Processes requests before or after route handlers. |
| Router | Maps HTTP methods and URL paths to handlers. |
| Controller | Handles HTTP request and response operations. |
| Service | Implements application and business logic. |
| Database layer | Handles persistent data operations. |
| Error middleware | Handles application errors centrally. |

# 🗁 Create the Project Directory

Create the project:

```bash
mkdir express-api
cd express-api
```

Initialize npm:

```bash
npm init -y
```

Configure the project metadata in `package.json`:

```json
{
  "name": "express-api",
  "version": "1.0.0",
  "private": true,
  "description": "REST API built with Express.js and TypeScript",
  "type": "module"
}
```

# 🗁 Install Express and Dependencies

Install Express:

```bash
npm install express
```

Install TypeScript and development dependencies:

```bash
npm install --save-dev typescript @types/node @types/express tsx
```

Install environment configuration and validation packages:

```bash
npm install dotenv zod
```

Install testing dependencies:

```bash
npm install --save-dev vitest supertest @types/supertest
```

Install ESLint and Prettier:

```bash
npm install --save-dev eslint @eslint/js typescript-eslint prettier
```

The main packages are:

| Package | Purpose |
|---|---|
| `express` | HTTP framework. |
| `@types/express` | Express TypeScript definitions. |
| `typescript` | Static type checking and compilation. |
| `tsx` | Executes TypeScript during development. |
| `dotenv` | Loads environment variables. |
| `zod` | Runtime schema validation. |
| `vitest` | Automated testing. |
| `supertest` | HTTP endpoint testing. |
| `eslint` | Code-quality checks. |
| `prettier` | Code formatting. |

# 🗁 Configure TypeScript

Generate the TypeScript configuration:

```bash
npx tsc --init
```

Use the following configuration in `tsconfig.json`:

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

The `NodeNext` module configuration provides compatibility with Node.js ECMAScript module resolution.

# 🗁 Create the Project Structure

Create the application directories:

```bash
mkdir -p src/config
mkdir -p src/controllers
mkdir -p src/middleware
mkdir -p src/routes
mkdir -p src/services
mkdir -p src/schemas
mkdir -p src/utils
mkdir -p tests
```

Create the initial files:

```bash
touch src/config/env.ts
touch src/controllers/health.controller.ts
touch src/middleware/error.middleware.ts
touch src/middleware/not-found.middleware.ts
touch src/routes/health.routes.ts
touch src/routes/index.ts
touch src/services/health.service.ts
touch src/schemas/health.schema.ts
touch src/utils/async-handler.ts
touch src/app.ts
touch src/server.ts
touch tests/health.test.ts
touch .env
touch .env.example
touch .gitignore
```

The resulting structure:

```text
express-api/
├── src/
│   ├── config/
│   │   └── env.ts
│   ├── controllers/
│   │   └── health.controller.ts
│   ├── middleware/
│   │   ├── error.middleware.ts
│   │   └── not-found.middleware.ts
│   ├── routes/
│   │   ├── health.routes.ts
│   │   └── index.ts
│   ├── schemas/
│   │   └── health.schema.ts
│   ├── services/
│   │   └── health.service.ts
│   ├── utils/
│   │   └── async-handler.ts
│   ├── app.ts
│   └── server.ts
├── tests/
│   └── health.test.ts
├── .env
├── .env.example
├── .gitignore
├── package.json
└── tsconfig.json
```

# 🗁 Configure Environment Variables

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

Configure `.gitignore`:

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

Never commit private environment configuration or credentials.

# 🗁 Load and Validate Environment Configuration

Create `src/config/env.ts`:

```typescript
import "dotenv/config";
import { z } from "zod";

const envSchema = z.object({
  NODE_ENV: z.enum(["development", "production", "test"])
    .default("development"),

  HOST: z.string().default("127.0.0.1"),

  PORT: z.coerce.number()
    .int()
    .min(1)
    .max(65535)
    .default(3000),
});

const parsedEnv = envSchema.safeParse(process.env);

if (!parsedEnv.success) {
  console.error("Invalid environment configuration:");
  console.error(parsedEnv.error.flatten().fieldErrors);

  throw new Error("Environment configuration validation failed");
}

export const env = {
  nodeEnv: parsedEnv.data.NODE_ENV,
  host: parsedEnv.data.HOST,
  port: parsedEnv.data.PORT,
};
```

This implementation:

* Loads environment variables.
* Validates the environment mode.
* Converts the port value into a number.
* Checks the valid port range.
* Stops application initialization when configuration is invalid.

# 🗁 Create the Health Service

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

The service contains the application logic for generating health information.

# 🗁 Create the Health Controller

Create `src/controllers/health.controller.ts`:

```typescript
import type { Request, Response } from "express";
import { getHealthStatus } from "../services/health.service.js";

export function getHealth(
  _request: Request,
  response: Response,
): void {
  response.status(200).json({
    data: getHealthStatus(),
  });
}
```

The controller is responsible for HTTP communication:

* Receives the request.
* Calls the service.
* Sets the response status.
* Returns JSON.

Business logic should remain in the service layer rather than being implemented directly inside controllers.

# 🗁 Create the Health Route

Create `src/routes/health.routes.ts`:

```typescript
import { Router } from "express";
import { getHealth } from "../controllers/health.controller.js";

const router = Router();

router.get("/", getHealth);

export default router;
```

Express routers allow related endpoints to be grouped into separate modules.

The health router defines a GET endpoint at its root path. The final URL depends on the prefix used when registering this router in the main application.

# 🗁 Create the Main Router

Create `src/routes/index.ts`:

```typescript
import { Router } from "express";
import healthRoutes from "./health.routes.js";

const router = Router();

router.use("/health", healthRoutes);

export default router;
```

The main router combines feature-specific routers.

The health endpoint is now available at:

```text
GET /health
```

As the application grows, additional routers can be registered:

```typescript
import { Router } from "express";
import healthRoutes from "./health.routes.js";
import userRoutes from "./user.routes.js";
import authRoutes from "./auth.routes.js";

const router = Router();

router.use("/health", healthRoutes);
router.use("/users", userRoutes);
router.use("/auth", authRoutes);

export default router;
```

The additional route modules should be created when those features are implemented.

# 🗁 Create Not Found Middleware

Create `src/middleware/not-found.middleware.ts`:

```typescript
import type { Request, Response } from "express";

export function notFoundHandler(
  request: Request,
  response: Response,
): void {
  response.status(404).json({
    error: {
      message: `Route not found: ${request.method} ${request.originalUrl}`,
    },
  });
}
```

This middleware handles requests that do not match any registered route.

# 🗁 Create Error Handling Middleware

Create `src/middleware/error.middleware.ts`:

```typescript
import type {
  ErrorRequestHandler,
} from "express";

export const errorHandler: ErrorRequestHandler = (
  error,
  _request,
  response,
  _next,
) => {
  console.error("Application error:", error);

  if (response.headersSent) {
    return;
  }

  response.status(500).json({
    error: {
      message: "Internal server error",
    },
  });
};
```

Express identifies error-handling middleware by its four-argument signature:

```typescript
(error, request, response, next)
```

The error middleware must be registered after the application routes and not-found middleware.

This basic implementation returns a generic 500 response. A production application should distinguish expected operational errors from unexpected programming errors and map known error types to appropriate status codes.

# 🗁 Create an Async Handler Utility

Asynchronous route handlers can reject promises. Express 5 automatically forwards rejected promises from async handlers to error-handling middleware.

For compatibility with Express 4, a reusable wrapper can forward rejected promises explicitly.

Create `src/utils/async-handler.ts`:

```typescript
import type {
  Request,
  Response,
  NextFunction,
  RequestHandler,
} from "express";

type AsyncController = (
  request: Request,
  response: Response,
  next: NextFunction,
) => Promise<unknown>;

export function asyncHandler(
  controller: AsyncController,
): RequestHandler {
  return (request, response, next) => {
    Promise.resolve(
      controller(request, response, next),
    ).catch(next);
  };
}
```

Example usage:

```typescript
import { Router } from "express";
import { asyncHandler } from "../utils/async-handler.js";

const router = Router();

router.get(
  "/",
  asyncHandler(async (_request, response) => {
    const users = await getUsersFromDatabase();

    response.status(200).json({
      data: users,
    });
  }),
);
```

For Express 5 applications, this wrapper is optional for ordinary async handlers because promise rejections are forwarded automatically.

# 🗁 Create the Express Application

Create `src/app.ts`:

```typescript
import express from "express";
import type { Express } from "express";

import apiRoutes from "./routes/index.js";
import { notFoundHandler } from "./middleware/not-found.middleware.js";
import { errorHandler } from "./middleware/error.middleware.js";

export function createApp(): Express {
  const app = express();

  app.disable("x-powered-by");

  app.use(express.json({ limit: "1mb" }));
  app.use(express.urlencoded({
    extended: true,
    limit: "1mb",
  }));

  app.use("/api/v1", apiRoutes);

  app.use(notFoundHandler);
  app.use(errorHandler);

  return app;
}
```

Important implementation details:

| Configuration | Purpose |
|---|---|
| `express()` | Creates an Express application. |
| `app.disable("x-powered-by")` | Removes the default Express identification header. |
| `express.json()` | Parses incoming JSON request bodies. |
| `express.urlencoded()` | Parses URL-encoded form data. |
| `app.use("/api/v1", apiRoutes)` | Registers versioned API routes. |
| `notFoundHandler` | Handles unmatched routes. |
| `errorHandler` | Handles application errors. |

The JSON and URL-encoded parsers are configured with request-size limits to reduce unnecessary resource consumption.

The health endpoint is now:

```text
GET /api/v1/health
```

# 🗁 Create the Server Entry Point

Create `src/server.ts`:

```typescript
import { createApp } from "./app.js";
import { env } from "./config/env.js";

const app = createApp();

const server = app.listen(env.port, env.host, () => {
  console.log(
    `Express API running at http://${env.host}:${env.port}`,
  );
});

function shutdown(signal: string): void {
  console.log(`${signal} received. Closing HTTP server...`);

  server.close((error) => {
    if (error) {
      console.error("Shutdown error:", error);
      process.exitCode = 1;
      return;
    }

    console.log("HTTP server closed.");
  });
}

process.on("SIGINT", () => shutdown("SIGINT"));
process.on("SIGTERM", () => shutdown("SIGTERM"));
```

The server entry point starts the HTTP listener and handles termination signals.

In a production application, graceful shutdown should also close database connections, Redis clients, message queues, and other resources. A shutdown timeout should be added to prevent indefinite termination.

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
    "lint": "eslint .",
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}
```

The scripts provide common project operations:

| Command | Purpose |
|---|---|
| `npm run dev` | Starts the development server with automatic restart. |
| `npm run build` | Compiles TypeScript into JavaScript. |
| `npm start` | Runs the compiled application. |
| `npm run typecheck` | Performs TypeScript checks. |
| `npm test` | Runs automated tests. |
| `npm run test:watch` | Runs tests in watch mode. |
| `npm run lint` | Checks code quality. |
| `npm run format` | Formats project files. |
| `npm run format:check` | Checks formatting. |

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

# 🗁 Write an API Integration Test

Supertest allows HTTP requests to be tested against an Express application without manually starting a network listener.

Create `tests/health.test.ts`:

```typescript
import { describe, expect, it } from "vitest";
import request from "supertest";

import { createApp } from "../src/app.js";

describe("Health API", () => {
  const app = createApp();

  it("returns the application health status", async () => {
    const response = await request(app)
      .get("/api/v1/health")
      .expect(200);

    expect(response.body.data.status).toBe("ok");
    expect(response.body.data.timestamp).toBeTruthy();
    expect(typeof response.body.data.uptime).toBe("number");
  });

  it("returns 404 for an unknown route", async () => {
    const response = await request(app)
      .get("/api/v1/unknown")
      .expect(404);

    expect(response.body.error.message).toContain("Route not found");
  });
});
```

Run the tests:

```bash
npm test
```

This test suite verifies:

* The health endpoint responds successfully.
* The response contains the expected health information.
* Unknown endpoints return HTTP 404.

# 🗁 Run the Development Server

Start the API:

```bash
npm run dev
```

Expected output:

```text
Express API running at http://127.0.0.1:3000
```

# 🗁 Test the API with cURL

Test the health endpoint:

```bash
curl -i http://127.0.0.1:3000/api/v1/health
```

Expected response:

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": {
    "status": "ok",
    "timestamp": "2026-12-05T10:00:00.000Z",
    "uptime": 12.345
  }
}
```

Test an unknown endpoint:

```bash
curl -i http://127.0.0.1:3000/api/v1/unknown
```

Expected response:

```http
HTTP/1.1 404 Not Found
Content-Type: application/json; charset=utf-8

{
  "error": {
    "message": "Route not found: GET /api/v1/unknown"
  }
}
```

# 🗁 Understand Express Middleware Execution

Middleware functions execute in the order in which they are registered.

A typical request-processing sequence:

```mermaid
flowchart TD
    A["Incoming Request"] --> B["Request Logging"]
    B --> C["JSON Body Parser"]
    C --> D["Security Middleware"]
    D --> E["Route Matching"]
    E --> F{"Route Found?"}
    F -->|Yes| G["Route Middleware"]
    G --> H["Controller"]
    H --> I["Response"]
    F -->|No| J["Not Found Middleware"]
    J --> I
    G -->|Error| K["Error Handler"]
    H -->|Error| K
    K --> I
```

Middleware registration order is important.

For example:

```typescript
app.use(express.json());
app.use("/api/v1", apiRoutes);
app.use(notFoundHandler);
app.use(errorHandler);
```

If the error middleware is registered before the routes, it will not handle errors generated by those later route handlers.

# 🗁 Add Security Middleware

For a more complete API, install Helmet:

```bash
npm install helmet
```

Add it to `src/app.ts`:

```typescript
import helmet from "helmet";

const app = express();

app.disable("x-powered-by");
app.use(helmet());
```

Helmet configures several HTTP security headers.

For APIs exposed to browsers, consider CORS configuration:

```bash
npm install cors
npm install --save-dev @types/cors
```

Example:

```typescript
import cors from "cors";

app.use(
  cors({
    origin: ["http://localhost:5173"],
    methods: ["GET", "POST", "PUT", "PATCH", "DELETE"],
    allowedHeaders: ["Content-Type", "Authorization"],
  }),
);
```

Use explicit trusted origins in production rather than allowing every origin by default.

Security middleware should be selected and configured according to the application's deployment model and client requirements.

# 🗁 Build the Production Application

Compile TypeScript:

```bash
npm run build
```

The output is generated in `dist/`.

Run the compiled application:

```bash
npm start
```

For a deployment environment, install production dependencies:

```bash
npm ci --omit=dev
```

The deployment artifact should contain:

* The compiled `dist/` directory.
* `package.json`.
* `package-lock.json`.
* Runtime environment configuration supplied securely.

# 🗁 Common Troubleshooting

**Cannot find module**

Check that the package is installed:

```bash
npm install
```

For local TypeScript imports using NodeNext module resolution, verify that relative import paths use `.js` extensions.

**Express does not parse JSON**

Ensure the JSON parser is registered before the routes:

```typescript
app.use(express.json());
app.use("/api/v1", apiRoutes);
```

Send the correct request header:

```http
Content-Type: application/json
```

**Unknown routes return HTML instead of JSON**

Register a custom not-found middleware after all routes:

```typescript
app.use(notFoundHandler);
```

**Errors are not reaching the error handler**

Ensure asynchronous operations forward rejected promises. Express 5 handles rejected promises from async handlers automatically. For Express 4, use `next(error)` or a wrapper such as `asyncHandler`.

**Port already in use**

Inspect the process using port 3000:

```bash
sudo ss -ltnp 'sport = :3000'
```

Stop the conflicting process or configure another port in `.env`.

**Environment validation fails**

Verify the `.env` file, variable names, supported `NODE_ENV` values, and port range.

**TypeScript build fails**

Run:

```bash
npm run typecheck
```

Review the compiler errors and verify that the project configuration, package module type, and import extensions are consistent.

# 🗁 Production Readiness Checklist

Before deploying the Express API, verify:

* [ ] A supported Node.js LTS version is used.
* [ ] Express and dependencies are installed and locked.
* [ ] TypeScript strict mode is enabled.
* [ ] Environment variables are validated.
* [ ] Request body size limits are configured.
* [ ] Middleware registration order is correct.
* [ ] Unknown routes return consistent JSON errors.
* [ ] Centralized error handling is implemented.
* [ ] Async errors are handled correctly.
* [ ] Security headers are configured.
* [ ] CORS origins are restricted appropriately.
* [ ] Authentication and authorization are applied to protected routes.
* [ ] Automated integration tests pass.
* [ ] Type checking and linting pass.
* [ ] Production build completes successfully.
* [ ] Graceful shutdown is implemented.
* [ ] Logging and monitoring are configured.
* [ ] HTTPS is enabled at the deployment boundary.

# 🗁 Final Project Structure

After completing this recipe, the project should resemble:

```text
express-api/
├── src/
│   ├── config/
│   │   └── env.ts
│   ├── controllers/
│   │   └── health.controller.ts
│   ├── middleware/
│   │   ├── error.middleware.ts
│   │   └── not-found.middleware.ts
│   ├── routes/
│   │   ├── health.routes.ts
│   │   └── index.ts
│   ├── schemas/
│   │   └── health.schema.ts
│   ├── services/
│   │   └── health.service.ts
│   ├── utils/
│   │   └── async-handler.ts
│   ├── app.ts
│   └── server.ts
├── tests/
│   └── health.test.ts
├── dist/
├── .env
├── .env.example
├── .gitignore
├── .prettierrc.json
├── .prettierignore
├── eslint.config.js
├── package-lock.json
├── package.json
└── tsconfig.json
```

# 🗁 Key Takeaways

* Express simplifies HTTP routing and request processing in Node.js applications.
* Middleware functions provide reusable request-processing capabilities.
* Routers help organize API endpoints into feature-specific modules.
* Controllers should handle HTTP communication while services contain business logic.
* Centralized error handling improves consistency and maintainability.
* Request validation and security middleware help protect API boundaries.
* Integration tests verify actual HTTP behavior without requiring a manually started server.
* TypeScript, automated tests, linting, and structured configuration provide a maintainable foundation.

The next recipe introduces NestJS, a structured Node.js framework that provides modules, controllers, dependency injection, providers, and a more opinionated application architecture.
