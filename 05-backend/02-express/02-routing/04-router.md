# Express.js Router

Express Router is a built-in feature that allows you to create modular, mountable route handlers.

It helps organize application routes into separate files instead of defining every route inside a single application file.

As an application grows, keeping all routes in `app.js` or `server.js` becomes difficult to maintain.

Express Router solves this problem by allowing you to group related routes into independent modules.

For example, an application might have:

* User routes.
* Product routes.
* Authentication routes.
* Order routes.
* Admin routes.

Each group can have its own router.

# 🗁 Understanding Express Router

Express provides the `express.Router()` method to create a router instance.

Example:

```javascript
import express from "express";

const router = express.Router();

router.get("/", (req, res) => {
  res.send("Users list");
});

export default router;
```

The router behaves like a smaller, modular routing system.

It supports many of the same routing features as an Express application, including:

* HTTP method handlers.
* Route parameters.
* Middleware.
* Nested routers.
* Error-handling middleware.
* Route-specific configuration.

A router does not listen for incoming network connections. It must be mounted inside an Express application or another router.

# 🗁 Creating a Basic Router

Create a separate router file for users.

Project structure:

```text
project/
├── src/
│   ├── routes/
│   │   └── user.routes.js
│   └── app.js
├── package.json
```

**user.routes.js**

```javascript
import express from "express";

const router = express.Router();

router.get("/", (req, res) => {
  res.json({
    message: "Users list",
  });
});

router.get("/:id", (req, res) => {
  res.json({
    message: "Single user",
    id: req.params.id,
  });
});

export default router;
```

This router defines two endpoints:

| Method | Router path | Purpose |
| --- | --- | --- |
| GET | `/` | Retrieve users |
| GET | `/:id` | Retrieve a specific user |

The router does not include the application's full URL prefix yet.

# 🗁 Mounting a Router

Use `app.use()` to mount a router inside the main Express application.

**app.js**

```javascript
import express from "express";
import userRouter from "./routes/user.routes.js";

const app = express();

app.use("/users", userRouter);

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

The router is mounted at:

```text
/users
```

Express combines the mount path with the router's internal paths.

The resulting endpoints are:

| HTTP method | Complete endpoint |
| --- | --- |
| GET | `/users` |
| GET | `/users/:id` |

Example requests:

```text
GET http://localhost:3000/users
GET http://localhost:3000/users/10
```

The first request matches the router's `/` route.

The second request matches its `/:id` route.

# 🗁 Understanding Router Path Composition

A router's route paths are relative to the path where the router is mounted.

Consider:

```javascript
app.use("/api/users", userRouter);
```

And inside `user.routes.js`:

```javascript
router.get("/", (req, res) => {
  res.send("Users");
});

router.get("/:id", (req, res) => {
  res.send(`User ${req.params.id}`);
});
```

The complete routes become:

```text
GET /api/users
GET /api/users/:id
```

Another example:

```javascript
app.use("/api/v1/users", userRouter);
```

The complete routes become:

```text
GET /api/v1/users
GET /api/v1/users/:id
```

This makes it easy to change an API prefix without modifying every route definition.

# 🗁 Organizing Multiple Routers

A real application usually has several resource groups.

Each resource can have its own router file.

Project structure:

```text
project/
├── src/
│   ├── routes/
│   │   ├── user.routes.js
│   │   ├── product.routes.js
│   │   └── order.routes.js
│   └── app.js
└── package.json
```

**user.routes.js**

```javascript
import express from "express";

const router = express.Router();

router.get("/", (req, res) => {
  res.json({
    resource: "users",
  });
});

export default router;
```

**product.routes.js**

```javascript
import express from "express";

const router = express.Router();

router.get("/", (req, res) => {
  res.json({
    resource: "products",
  });
});

export default router;
```

**order.routes.js**

```javascript
import express from "express";

const router = express.Router();

router.get("/", (req, res) => {
  res.json({
    resource: "orders",
  });
});

export default router;
```

**app.js**

```javascript
import express from "express";

import userRouter from "./routes/user.routes.js";
import productRouter from "./routes/product.routes.js";
import orderRouter from "./routes/order.routes.js";

const app = express();

app.use("/users", userRouter);
app.use("/products", productRouter);
app.use("/orders", orderRouter);

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

Now each resource has an independent routing module.

This improves:

* Code organization.
* Maintainability.
* Separation of concerns.
* Route reusability.
* Team collaboration.

# 🗁 Understanding Router Middleware

Express Router supports middleware that applies to routes within that router.

Use `router.use()` to register router-level middleware.

Example:

```javascript
import express from "express";

const router = express.Router();

const logRequest = (req, res, next) => {
  console.log(`${req.method} ${req.originalUrl}`);
  next();
};

router.use(logRequest);

router.get("/", (req, res) => {
  res.send("Users list");
});

router.get("/:id", (req, res) => {
  res.send(`User ${req.params.id}`);
});

export default router;
```

The middleware runs for requests that enter this router, subject to its mounting path and middleware ordering.

This is useful for:

* Logging.
* Authentication.
* Authorization.
* Request validation.
* Resource-specific processing.

# 🗁 Understanding Route-Specific Middleware

You can also attach middleware to individual router routes.

Example:

```javascript
import express from "express";

const router = express.Router();

const authenticate = (req, res, next) => {
  const token = req.headers.authorization;

  if (!token) {
    return res.status(401).json({
      message: "Authentication required",
    });
  }

  next();
};

router.get("/", (req, res) => {
  res.json({
    message: "Public users list",
  });
});

router.get("/:id", authenticate, (req, res) => {
  res.json({
    message: "Protected user details",
    id: req.params.id,
  });
});

export default router;
```

In this example:

* `GET /users` is public.
* `GET /users/:id` requires the authentication middleware to pass.

The example only checks whether an authorization header exists. A real authentication middleware must verify the credentials or token before trusting the request.

# 🗁 Understanding Router-Level Authentication

When an entire router requires authentication, register authentication middleware before its protected routes.

Example:

```javascript
import express from "express";

const router = express.Router();

const authenticate = (req, res, next) => {
  const token = req.headers.authorization;

  if (!token) {
    return res.status(401).json({
      message: "Unauthorized",
    });
  }

  next();
};

router.use(authenticate);

router.get("/", (req, res) => {
  res.json({
    message: "Protected users list",
  });
});

router.get("/:id", (req, res) => {
  res.json({
    message: "Protected user details",
    id: req.params.id,
  });
});

export default router;
```

Mounting:

```javascript
app.use("/admin/users", adminUserRouter);
```

All routes handled by this router pass through the authentication middleware.

Middleware order matters. Register router-level middleware before the routes it should protect.

# 🗁 Understanding express.Router Options

`express.Router()` accepts an options object.

Example:

```javascript
const router = express.Router({
  caseSensitive: false,
  strict: false,
  mergeParams: false,
});
```

Important options:

| Option | Purpose |
| --- | --- |
| `caseSensitive` | Controls whether route matching is case-sensitive |
| `strict` | Controls whether trailing slashes are treated differently |
| `mergeParams` | Allows a child router to access parameters from its parent router |

**caseSensitive**

By default, Express route matching is case-insensitive.

For example, these paths normally match the same route:

```text
/users
/Users
/USERS
```

When `caseSensitive` is enabled, letter casing matters.

**strict**

By default, trailing slashes are generally treated as equivalent.

For example:

```text
/users
/users/
```

With strict routing enabled, these paths are treated differently.

**mergeParams**

By default, a child router does not automatically inherit route parameters from its parent router.

Set `mergeParams: true` when the child router needs access to parent route parameters.

# 🗁 Understanding Router Parameter Merging

Consider a parent route containing a user ID:

```javascript
app.use("/users/:userId/orders", orderRouter);
```

The child router may need access to `userId`.

Create the child router with `mergeParams: true`.

**order.routes.js**

```javascript
import express from "express";

const router = express.Router({
  mergeParams: true,
});

router.get("/", (req, res) => {
  res.json({
    userId: req.params.userId,
    message: "User orders",
  });
});

router.get("/:orderId", (req, res) => {
  res.json({
    userId: req.params.userId,
    orderId: req.params.orderId,
  });
});

export default router;
```

**app.js**

```javascript
import express from "express";
import orderRouter from "./routes/order.routes.js";

const app = express();

app.use("/users/:userId/orders", orderRouter);

app.listen(3000);
```

Requests:

```text
GET /users/10/orders
GET /users/10/orders/500
```

The first response contains:

```json
{
  "userId": "10",
  "message": "User orders"
}
```

The second response contains:

```json
{
  "userId": "10",
  "orderId": "500"
}
```

Without `mergeParams: true`, the child router would not automatically receive the parent router's `userId` parameter.

# 🗁 Understanding Router.param()

Express provides `router.param()` to register parameter-specific middleware.

It runs when a matching route contains the specified parameter.

Example:

```javascript
import express from "express";

const router = express.Router();

router.param("userId", (req, res, next, userId) => {
  if (!/^\d+$/.test(userId)) {
    return res.status(400).json({
      message: "Invalid user ID",
    });
  }

  req.userId = Number(userId);

  next();
});

router.get("/:userId", (req, res) => {
  res.json({
    userId: req.userId,
  });
});

export default router;
```

Request:

```text
GET /users/10
```

Response:

```json
{
  "userId": 10
}
```

Invalid request:

```text
GET /users/abc
```

Response:

```json
{
  "message": "Invalid user ID"
}
```

`router.param()` is useful for:

* Validating route parameters.
* Loading resources.
* Performing parameter-specific authorization.
* Attaching resolved resources to the request object.

Use it carefully because parameter middleware should not introduce unnecessary database queries or duplicate work.

# 🗁 Understanding express.Router() vs express()

Both `express()` and `express.Router()` provide routing and middleware functionality, but they serve different purposes.

| Feature | `express()` | `express.Router()` |
| --- | --- | --- |
| Creates an application | Yes | No |
| Can listen on a network port | Yes, using `listen()` | No |
| Supports HTTP route handlers | Yes | Yes |
| Supports middleware | Yes | Yes |
| Can be mounted with `use()` | Not typically needed for the main app | Yes |
| Supports modular routing | Yes | Yes, as a mountable module |
| Provides application settings | Yes | Router-specific behavior and options |

An Express application is the main application instance.

An Express Router is a modular routing component mounted inside that application or another router.

# 🗁 Understanding Router Mount Paths

You can mount routers at different paths.

Example:

```javascript
app.use("/api/users", userRouter);
app.use("/api/products", productRouter);
app.use("/api/orders", orderRouter);
```

You can also mount the same router at multiple paths when that behavior is appropriate:

```javascript
app.use("/api/users", userRouter);
app.use("/users", userRouter);
```

The same router will be available under both prefixes.

Be careful when mounting a router multiple times because middleware and route behavior may run for requests under each mount point.

# 🗁 Building a Practical Router-Based Application

A clean Express project can separate application setup, route definitions, and server startup.

Project structure:

```text
project/
├── src/
│   ├── routes/
│   │   ├── user.routes.js
│   │   ├── product.routes.js
│   │   └── order.routes.js
│   ├── app.js
│   └── server.js
├── package.json
└── .env
```

**user.routes.js**

```javascript
import express from "express";

const router = express.Router();

router.get("/", (req, res) => {
  res.json({
    message: "All users",
  });
});

router.get("/:id", (req, res) => {
  res.json({
    message: "User details",
    id: req.params.id,
  });
});

router.post("/", (req, res) => {
  res.status(201).json({
    message: "User created",
    data: req.body,
  });
});

export default router;
```

**product.routes.js**

```javascript
import express from "express";

const router = express.Router();

router.get("/", (req, res) => {
  res.json({
    message: "All products",
  });
});

router.get("/:id", (req, res) => {
  res.json({
    message: "Product details",
    id: req.params.id,
  });
});

export default router;
```

**order.routes.js**

```javascript
import express from "express";

const router = express.Router();

router.get("/", (req, res) => {
  res.json({
    message: "All orders",
  });
});

router.get("/:id", (req, res) => {
  res.json({
    message: "Order details",
    id: req.params.id,
  });
});

export default router;
```

**app.js**

```javascript
import express from "express";

import userRouter from "./routes/user.routes.js";
import productRouter from "./routes/product.routes.js";
import orderRouter from "./routes/order.routes.js";

const app = express();

app.use(express.json());

app.use("/api/users", userRouter);
app.use("/api/products", productRouter);
app.use("/api/orders", orderRouter);

export default app;
```

**server.js**

```javascript
import app from "./app.js";

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

This structure separates responsibilities:

* Route files define resource-specific endpoints.
* `app.js` configures middleware and mounts routers.
* `server.js` starts the HTTP server.

This separation also makes the Express application easier to test without starting a network listener.

# 🗁 Common Router Mistakes

**Forgetting to export the router**

A router must be exported before another module can import and mount it.

**Forgetting to mount the router**

Defining routes inside a router file does not automatically make them accessible.

Use `app.use()` or another router's `use()` method.

**Using incorrect mount paths**

Express combines the mount path with the router's internal route path.

Avoid accidentally duplicating prefixes.

**Forgetting middleware order**

Middleware registered after a route generally cannot process requests that have already completed in that route.

Register shared router middleware before the routes that require it.

**Expecting parent parameters without mergeParams**

Set `mergeParams: true` when a child router needs parameters from its parent.

**Calling app.listen() inside a router module**

Routers are routing components, not independent HTTP servers.

Start the application from the main server module.

**Putting every route in one file**

Large routing files become difficult to maintain.

Group routes by resource or application feature.

# 🗁 Best Practices

* Create separate routers for independent resources.
* Use descriptive route filenames such as `user.routes.js`.
* Mount routers under consistent API prefixes.
* Keep route definitions focused on HTTP-level concerns.
* Move complex business logic into service modules.
* Apply authentication and authorization at appropriate router or route levels.
* Register middleware in the correct order.
* Use `mergeParams` only when child routers need parent parameters.
* Validate route parameters before using them.
* Keep application configuration separate from server startup.
* Avoid circular imports between routers and application modules.
* Test routers independently where practical.

# 🗁 Practical Exercises

* Create a user router using `express.Router()`.
* Define routes for listing and retrieving users.
* Mount the user router under `/api/users`.
* Create separate product and order routers.
* Add a shared router-level logging middleware.
* Add route-specific authentication middleware.
* Create a protected admin router.
* Experiment with `caseSensitive` and `strict` options.
* Create a child router that uses `mergeParams`.
* Implement parameter validation using `router.param()`.
* Mount the same router under two different prefixes.
* Separate application setup from server startup.
* Organize a small REST API using independent routers.

# 🗁 Key Takeaways

* Express Router creates modular, mountable routing components.
* Use `express.Router()` to create a router instance.
* Use `router.get()`, `router.post()`, and other HTTP methods to define routes.
* Use `app.use()` to mount a router.
* Express combines the mount path with the router's internal paths.
* Routers support middleware, route parameters, and nested routing.
* `router.use()` registers router-level middleware.
* `mergeParams: true` exposes parent route parameters to child routers.
* `router.param()` provides parameter-specific processing.
* Routers improve modularity, maintainability, and separation of concerns.
* The main Express application remains responsible for starting the HTTP server.
