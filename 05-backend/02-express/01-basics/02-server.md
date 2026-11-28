# Creating an Express Server

An Express server is a Node.js HTTP server that uses the Express framework to handle incoming requests and send responses.

Express provides an application interface for defining routes, registering middleware, and managing HTTP request-response behavior.

Understanding how to create and configure an Express server is one of the first steps toward building backend applications and REST APIs.

# 🗁 Understanding an Express Server

An Express server listens for incoming HTTP requests on a specified network port.

When a client sends a request, Express processes it through the configured middleware and routes, then sends an appropriate response.

Example:

```text
        Client
          |
          | HTTP Request
          v
    Express Application
          |
          v
    Middleware Processing
          |
          v
      Route Handler
          |
          v
     HTTP Response
          |
          v
        Client
```

An Express server commonly handles:

* Incoming HTTP requests.
* URL routing.
* Request parameters.
* Request bodies.
* Authentication and authorization middleware.
* Business logic execution.
* Database operations.
* HTTP responses.
* Error handling.

# 🗁 Creating an Express Application

First, import Express:

```javascript
import express from "express";
```

Create an application instance:

```javascript
const app = express();
```

The `express()` function creates an Express application.

The returned `app` object provides methods for configuring the application, registering middleware, defining routes, and controlling request handling.

# 🗁 Creating Your First Express Server

Create a `server.js` file:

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

Start the server:

```bash
node server.js
```

Expected terminal output:

```text
Server running at http://localhost:3000
```

Open the following address:

```text
http://localhost:3000
```

Expected response:

```text
Hello from Express.js
```

The server is now listening for HTTP requests on port `3000`.

# 🗁 Understanding express()

The `express()` function creates an Express application instance.

```javascript
const app = express();
```

The application instance provides methods for managing the server application.

Common methods include:

| Method | Purpose |
| --- | --- |
| `app.use()` | Registers application-level middleware |
| `app.get()` | Handles GET requests |
| `app.post()` | Handles POST requests |
| `app.put()` | Handles PUT requests |
| `app.patch()` | Handles PATCH requests |
| `app.delete()` | Handles DELETE requests |
| `app.all()` | Handles all HTTP methods for a matching path |
| `app.route()` | Defines multiple methods for one route path |
| `app.listen()` | Starts an HTTP server |
| `app.set()` | Configures application settings |
| `app.get()` | Retrieves an application setting when called with one argument |

Notice that `app.get()` has two uses:

* With a path and callback, it defines a GET route.
* With a setting name, it retrieves an application setting.

Example:

```javascript
app.set("view engine", "ejs");

const viewEngine = app.get("view engine");

console.log(viewEngine);
```

# 🗁 Understanding app.listen()

The `app.listen()` method starts an HTTP server and makes the application available on a specified port.

Example:

```javascript
app.listen(3000);
```

You can also provide a callback:

```javascript
app.listen(3000, () => {
  console.log("Server started successfully");
});
```

The callback executes after the server begins listening.

Under the hood, `app.listen()` creates and starts a Node.js HTTP server.

It is conceptually similar to:

```javascript
import express from "express";
import { createServer } from "node:http";

const app = express();

const server = createServer(app);

server.listen(3000, () => {
  console.log("HTTP server started");
});
```

This distinction becomes important when configuring HTTP server features that Express does not directly manage.

# 🗁 Understanding the Server Port

A port identifies a communication endpoint on a host.

Express servers commonly use ports such as:

* `3000`
* `4000`
* `5000`
* `8000`
* `8080`

Example:

```javascript
app.listen(5000, () => {
  console.log("Server running on port 5000");
});
```

The application can then be accessed through:

```text
http://localhost:5000
```

A port must be available before the server can bind to it.

If another process already uses the port, Node.js may report an `EADDRINUSE` error.

# 🗁 Using Environment Variables for the Port

Hardcoding a port is acceptable for simple examples, but applications should usually support configurable ports.

Example `.env` file:

```env
PORT=3000
```

Load the environment variables:

```javascript
import "dotenv/config";
import express from "express";

const app = express();

const PORT = process.env.PORT || 3000;

app.get("/", (request, response) => {
  response.send("Express server is running");
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

Alternatively, recent Node.js versions can load environment files directly:

```bash
node --env-file=.env server.js
```

Environment-based configuration makes the same application easier to run in development, testing, and production.

# 🗁 Understanding Host Binding

A server can listen on a specific network interface or address.

Example:

```javascript
app.listen(3000, "127.0.0.1", () => {
  console.log("Server listening on localhost");
});
```

Common host addresses:

| Host | Meaning |
| --- | --- |
| `127.0.0.1` | IPv4 loopback interface |
| `localhost` | Local hostname, commonly resolving to loopback |
| `0.0.0.0` | All available IPv4 interfaces |
| `::1` | IPv6 loopback interface |
| `::` | IPv6 unspecified address; behavior may include IPv4 depending on the operating system |

To make a server accessible through its available network interfaces, applications commonly bind to:

```javascript
app.listen(3000, "0.0.0.0");
```

This is frequently used in containers and deployment environments.

Binding to all interfaces does not itself configure firewalls, routing, or external network accessibility.

# 🗁 Understanding the Server Object

The `app.listen()` method returns a Node.js HTTP server instance.

Example:

```javascript
const server = app.listen(3000, () => {
  console.log("Server started");
});
```

The returned server object provides methods and events for managing the HTTP server.

For example:

```javascript
server.close(() => {
  console.log("Server closed");
});
```

The server object can also be used to configure:

* Timeouts.
* Connection handling.
* Server lifecycle.
* Listening addresses.
* HTTP server events.

# 🗁 Using Node.js HTTP Server Directly

Express applications can create an HTTP server explicitly using `node:http`.

Example:

```javascript
import express from "express";
import { createServer } from "node:http";

const app = express();

app.get("/", (request, response) => {
  response.send("Hello from Express");
});

const server = createServer(app);

server.listen(3000, () => {
  console.log("HTTP server running on port 3000");
});
```

This approach is useful when the application needs direct access to the HTTP server instance.

For example, the same HTTP server can host an Express application and a WebSocket server.

# 🗁 Creating Separate app.js and server.js Files

For maintainable applications, separate Express configuration from HTTP server startup.

Example project structure:

```text
express-app/
│
├── src/
│   ├── app.js
│   └── server.js
│
├── package.json
└── package-lock.json
```

**app.js**

```javascript
import express from "express";

const app = express();

app.use(express.json());

app.get("/", (request, response) => {
  response.json({
    message: "Express application is running",
  });
});

app.get("/health", (request, response) => {
  response.status(200).json({
    status: "healthy",
  });
});

export default app;
```

**server.js**

```javascript
import "dotenv/config";
import app from "./app.js";

const PORT = process.env.PORT || 3000;

const server = app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});

export default server;
```

Responsibilities are separated:

| File | Responsibility |
| --- | --- |
| `app.js` | Express instance, middleware, and routes |
| `server.js` | Environment configuration and HTTP server startup |

This separation also makes automated application testing easier because tests can import the Express application without automatically opening a network port.

# 🗁 Understanding Server Startup

A typical Express application starts through several stages.

```text
Application Starts
        |
        v
Load Environment Variables
        |
        v
Initialize Dependencies
        |
        v
Configure Express
        |
        v
Register Middleware
        |
        v
Register Routes
        |
        v
Start HTTP Server
        |
        v
Accept Incoming Requests
```

The exact startup process depends on the application's architecture.

For example, an application may need to establish a database connection before accepting requests.

# 🗁 Waiting for Database Initialization

If an application requires a database connection, initialize it before starting the server.

Example:

```javascript
import app from "./app.js";
import { connectDatabase } from "./config/database.js";

const PORT = process.env.PORT || 3000;

async function startServer() {
  try {
    await connectDatabase();

    app.listen(PORT, () => {
      console.log(`Server running on port ${PORT}`);
    });
  } catch (error) {
    console.error("Application startup failed:", error);

    process.exitCode = 1;
  }
}

startServer();
```

The server starts listening only after the database connection succeeds.

This prevents the application from accepting requests before required dependencies are available.

# 🗁 Handling Server Startup Errors

Server startup can fail for several reasons:

* Port already in use.
* Insufficient permissions.
* Invalid configuration.
* Missing environment variables.
* Database initialization failure.
* Network interface problems.

You can handle HTTP server errors through its `error` event.

Example:

```javascript
import express from "express";

const app = express();

const server = app.listen(3000, () => {
  console.log("Server started");
});

server.on("error", (error) => {
  console.error("HTTP server error:", error);

  process.exitCode = 1;
});
```

For production applications, startup failure handling should also close resources that were initialized before the failure occurred.

# 🗁 Handling Graceful Server Shutdown

A production server should stop accepting new connections and allow ongoing requests to finish before exiting.

Node.js exposes process signals such as `SIGINT` and `SIGTERM`.

Example:

```javascript
import express from "express";

const app = express();

const server = app.listen(3000, () => {
  console.log("Server started");
});

function shutdown(signal) {
  console.log(`${signal} received`);

  server.close((error) => {
    if (error) {
      console.error("Server shutdown failed:", error);
      process.exitCode = 1;
      return;
    }

    console.log("Server closed successfully");
  });
}

process.on("SIGINT", () => {
  shutdown("SIGINT");
});

process.on("SIGTERM", () => {
  shutdown("SIGTERM");
});
```

`server.close()` stops accepting new connections and waits for existing connections to finish.

A production shutdown implementation should also:

* Stop background workers.
* Close database connections.
* Stop scheduled jobs.
* Close message queue consumers.
* Enforce a shutdown deadline.
* Handle long-lived connections appropriately.

# 🗁 Testing the Express Server

After starting the server, test its endpoints.

Using a browser:

```text
http://localhost:3000
```

Using curl:

```bash
curl http://localhost:3000
```

Test a JSON endpoint:

```bash
curl http://localhost:3000/health
```

Expected response:

```json
{
  "status": "healthy"
}
```

You can also use tools such as Postman, Insomnia, or automated HTTP testing libraries.

# 🗁 Common Server Problems

**EADDRINUSE**

The selected port is already being used by another process.

Solution:

* Stop the process using that port.
* Select another port.
* Configure the port through an environment variable.

**ERR_MODULE_NOT_FOUND**

Node.js cannot find an imported module.

Solution:

* Verify the import path.
* Check the file extension.
* Confirm the dependency is installed.
* Verify the package module configuration.

**Server starts but cannot be accessed externally**

Possible causes:

* Listening only on the loopback interface.
* Firewall restrictions.
* Container port not published.
* Incorrect network configuration.
* Reverse proxy configuration problems.

**Server exits immediately**

Possible causes:

* Startup exceptions.
* Failed dependency initialization.
* Incorrect process configuration.
* Unhandled startup errors.

Inspect the terminal output and application logs to identify the cause.

# 🗁 Best Practices

* Separate Express application configuration from server startup.
* Use environment variables for ports and deployment configuration.
* Use a supported Node.js version.
* Register middleware and routes before starting the server.
* Initialize required dependencies before accepting requests.
* Handle server startup errors.
* Implement graceful shutdown.
* Avoid hardcoding environment-specific configuration.
* Keep server lifecycle management outside route handlers.
* Expose health endpoints for operational monitoring.
* Avoid exposing internal errors to clients.
* Use a process manager or container orchestration platform for production process management.

# 🗁 Practical Exercises

* Create a basic Express application.
* Start an HTTP server on port `3000`.
* Change the server port.
* Configure the port using an environment variable.
* Bind the server to `127.0.0.1`.
* Bind the server to `0.0.0.0`.
* Create separate `app.js` and `server.js` files.
* Create a health check endpoint.
* Create an HTTP server using `node:http`.
* Handle the HTTP server's `error` event.
* Connect to a database before starting the server.
* Implement graceful shutdown using `SIGINT`.
* Test the server using curl and Postman.
* Simulate a port conflict and investigate the error.
* Run the application using Node.js watch mode.

# 🗁 Key Takeaways

* An Express server is built using an Express application instance.
* `express()` creates the application.
* `app.listen()` starts the HTTP server.
* `app.listen()` returns a Node.js HTTP server instance.
* Express can also be passed directly to `node:http`'s `createServer()`.
* Environment variables make server configuration flexible.
* Host binding determines which network interfaces can accept connections.
* Separating `app.js` and `server.js` improves maintainability and testability.
* Required dependencies should be initialized before accepting requests.
* Server startup errors should be handled.
* Graceful shutdown allows ongoing work and connections to finish cleanly.
* A production server requires lifecycle management, monitoring, and operational configuration.
