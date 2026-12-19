# Express.js Route Basics

Routing is a core part of building applications with Express.js. As an application grows, defining every endpoint directly inside the main application file can become difficult to maintain.

Express provides `express.Router()` to create modular, mountable route handlers.

A router allows you to organize related endpoints into separate files and connect them to the main Express application.

This approach improves code organization, maintainability, scalability, and separation of responsibilities.

# 🗁 Understanding Express Routing

Express routing determines how an application responds to incoming HTTP requests based on their methods and URL paths.

For example, an application might expose these endpoints:

```text
GET     /api/users
GET     /api/users/10
POST    /api/users
PATCH   /api/users/10
DELETE  /api/users/10

GET     /api/products
GET     /api/products/20
POST    /api/products
```

Each endpoint represents a particular operation.

In a small application, these routes can be registered directly on the Express application.

```javascript
import express from "express";

const app = express();

app.get("/api/users", (req, res) => {
  res.json([]);
});

app.get("/api/products", (req, res) => {
  res.json([]);
});

app.listen(3000);
```

However, placing every route in one file creates problems as the application grows.

A better approach is to separate routes into modules.

# 🗁 Understanding express.Router()

`express.Router()` creates a new router instance.

A router behaves like a smaller Express application with its own routing and middleware capabilities.

Example:

```javascript
import express from "express";

const router = express.Router();

router.get("/", (req, res) => {
  res.send("Users list");
});

router.get("/:id", (req, res) => {
  res.send(`User ID: ${req.params.id}`);
});

export default router;
```

The router can then be imported into the main application.

```javascript
import express from "express";
import userRouter from "./routes/user.routes.js";

const app = express();

app.use("/api/users", userRouter);

app.listen(3000);
```

The router defines the relative paths, while `app.use()` determines the mount path.

The resulting endpoints are:

```text
GET /api/users
GET /api/users/10
```

This separation makes route definitions reusable and easier to manage.

# 🗁 Creating a Basic Router

Let's create a simple Express application with separate user routes.

Project structure:

```text
express-app/
│
├── src/
│   ├── routes/
│   │   └── user.routes.js
│   │
│   ├── app.js
│   └── server.js
│
├── package.json
└── package-lock.json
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
    message: "Single user",
    id: req.params.id,
  });
});

router.post("/", (req, res) => {
  res.status(201).json({
    message: "User created",
  });
});

export default router;
```

**app.js**

```javascript
import express from "express";
import userRouter from "./routes/user.routes.js";

const app = express();

app.use(express.json());

app.use("/api/users", userRouter);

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

The application now has a dedicated module for user-related routes.

# 🗁 Understanding Router Mounting

Mounting connects a router to an Express application or another router.

Example:

```javascript
app.use("/api/users", userRouter);
```

Here:

* `/api/users` is the mount path.
* `userRouter` contains the route definitions.
* Requests matching the mount path are passed to the router.

Suppose the router defines:

```javascript
router.get("/", (req, res) => {
  res.send("Users");
});

router.get("/:id", (req, res) => {
  res.send(`User ${req.params.id}`);
});
```

The final paths become:

| Router Path | Mount Path | Final Endpoint |
| --- | --- | --- |
| `/` | `/api/users` | `/api/users` |
| `/:id` | `/api/users` | `/api/users/:id` |

Mounting allows the same router to be used under different application paths when appropriate.

# 🗁 Understanding Router HTTP Methods

An Express router supports the same common HTTP method interfaces as an Express application.

Example:

```javascript
import express from "express";

const router = express.Router();

router.get("/", (req, res) => {
  res.send("GET users");
});

router.post("/", (req, res) => {
  res.send("POST user");
});

router.put("/:id", (req, res) => {
  res.send(`PUT user ${req.params.id}`);
});

router.patch("/:id", (req, res) => {
  res.send(`PATCH user ${req.params.id}`);
});

router.delete("/:id", (req, res) => {
  res.send(`DELETE user ${req.params.id}`);
});

export default router;
```

The router can organize all operations associated with a particular resource.

# 🗁 Understanding router.use()

The `router.use()` method registers middleware on a router.

Middleware registered through `router.use()` can execute for requests handled by that router.

Example:

```javascript
import express from "express";

const router = express.Router();

router.use((req, res, next) => {
  console.log("User router middleware");

  next();
});

router.get("/", (req, res) => {
  res.send("Users list");
});

export default router;
```

The middleware runs before the matching route handler.

Router-level middleware is useful for:

* Authentication checks.
* Request logging.
* Resource-specific authorization.
* Request preprocessing.
* Shared validation logic.

Middleware is covered in greater detail in the dedicated middleware section.

# 🗁 Understanding Router-Level Configuration

A router can be configured independently of the main Express application.

Example:

```javascript
const router = express.Router({
  caseSensitive: true,
  strict: true,
});
```

These options configure route matching behavior.

| Option | Purpose |
| --- | --- |
| `caseSensitive` | Enables case-sensitive route matching |
| `strict` | Makes trailing slashes significant |

For example, with strict routing enabled:

```text
/users
/users/
```

are treated as different paths.

With case-sensitive routing enabled:

```text
/users
/Users
```

are treated as different paths.

These options are useful when a router requires behavior different from the application defaults.

# 🗁 Understanding Router Options

The router factory accepts configuration options.

Example:

```javascript
const router = express.Router({
  mergeParams: true,
  caseSensitive: false,
  strict: false,
});
```

One particularly useful option is `mergeParams`.

It allows a child router to access route parameters inherited from its parent router.

Without it, parameters from the parent route are not automatically available inside the child router.

Consider this example:

**app.js**

```javascript
import express from "express";
import userRouter from "./routes/user.routes.js";

const app = express();

app.use("/users/:userId/posts", userRouter);

app.listen(3000);
```

**user.routes.js**

```javascript
import express from "express";

const router = express.Router({
  mergeParams: true,
});

router.get("/", (req, res) => {
  res.json({
    userId: req.params.userId,
    message: "User posts",
  });
});

export default router;
```

Request:

```text
GET /users/10/posts
```

Response:

```json
{
  "userId": "10",
  "message": "User posts"
}
```

The `mergeParams: true` option makes the parent route's `userId` parameter accessible inside the child router.

# 🗁 Understanding Multiple Routers

A larger application usually contains multiple routers for different resources.

Example project structure:

```text
src/
│
├── routes/
│   ├── user.routes.js
│   ├── product.routes.js
│   └── order.routes.js
│
├── app.js
└── server.js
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

app.use("/api/users", userRouter);
app.use("/api/products", productRouter);
app.use("/api/orders", orderRouter);

export default app;
```

Each router handles its own resource.

The main application connects these routers to the appropriate API paths.

# 🗁 Understanding Nested Routers

Nested routers allow related resources to be organized hierarchically.

For example:

```text
/users/:userId/posts
/users/:userId/posts/:postId
```

A user may have multiple posts, so organizing post routes under a user resource can be useful.

Project structure:

```text
src/
│
├── routes/
│   ├── user.routes.js
│   └── post.routes.js
│
├── app.js
└── server.js
```

**post.routes.js**

```javascript
import express from "express";

const router = express.Router({
  mergeParams: true,
});

router.get("/", (req, res) => {
  res.json({
    userId: req.params.userId,
    posts: [],
  });
});

router.get("/:postId", (req, res) => {
  res.json({
    userId: req.params.userId,
    postId: req.params.postId,
  });
});

export default router;
```

**user.routes.js**

```javascript
import express from "express";
import postRouter from "./post.routes.js";

const router = express.Router();

router.use("/:userId/posts", postRouter);

export default router;
```

**app.js**

```javascript
import express from "express";
import userRouter from "./routes/user.routes.js";

const app = express();

app.use("/api/users", userRouter);

export default app;
```

The resulting endpoints are:

```text
GET /api/users/10/posts
GET /api/users/10/posts/50
```

Nested routers are useful for resources that have a clear parent-child relationship.

However, avoid excessive nesting. Deep URL structures can become difficult to maintain.

# 🗁 Understanding Route Separation

A useful routing architecture separates endpoint definitions from business logic.

For example:

```text
src/
│
├── routes/
│   └── user.routes.js
│
├── controllers/
│   └── user.controller.js
│
├── services/
│   └── user.service.js
│
├── app.js
└── server.js
```

The responsibilities are different:

| Layer | Responsibility |
| --- | --- |
| Routes | Define endpoint paths and HTTP methods |
| Controllers | Handle request and response processing |
| Services | Implement business logic |
| Data access | Communicate with databases or external data sources |

Example:

**user.routes.js**

```javascript
import express from "express";
import {
  getUsers,
  getUserById,
} from "../controllers/user.controller.js";

const router = express.Router();

router.get("/", getUsers);
router.get("/:id", getUserById);

export default router;
```

**user.controller.js**

```javascript
export function getUsers(req, res) {
  res.json({
    users: [],
  });
}

export function getUserById(req, res) {
  res.json({
    id: req.params.id,
  });
}
```

The route module defines the endpoints, while the controller handles the request.

This separation becomes increasingly valuable as an application grows.

# 🗁 Understanding Route Registration Order

Express processes middleware and routes in registration order.

Consider:

```javascript
router.get("/:id", (req, res) => {
  res.send(`User ID: ${req.params.id}`);
});

router.get("/profile", (req, res) => {
  res.send("User profile");
});
```

The first route can match `/profile`, treating `profile` as the `id`.

The second route may therefore never execute for that request.

A better arrangement is:

```javascript
router.get("/profile", (req, res) => {
  res.send("User profile");
});

router.get("/:id", (req, res) => {
  res.send(`User ID: ${req.params.id}`);
});
```

Register more specific routes before broader parameterized routes when their paths overlap.

# 🗁 Understanding Router Reusability

A router can be mounted at different paths.

Example:

```javascript
import express from "express";

const router = express.Router();

router.get("/", (req, res) => {
  res.json({
    message: "Shared resource",
  });
});

export default router;
```

Mount the same router more than once:

```javascript
import express from "express";
import sharedRouter from "./routes/shared.routes.js";

const app = express();

app.use("/api/public", sharedRouter);
app.use("/api/internal", sharedRouter);
```

The same route definition is now available through both mount paths.

This is useful when routes genuinely share behavior, although different access policies may require separate middleware or router configuration.

# 🗁 Understanding Router-Level 404 Handling

A router can define a fallback handler for requests that reach it without matching one of its routes.

Example:

```javascript
const router = express.Router();

router.get("/", (req, res) => {
  res.send("Users list");
});

router.use((req, res) => {
  res.status(404).json({
    message: "User endpoint not found",
  });
});
```

When mounted:

```javascript
app.use("/api/users", router);
```

A request to:

```text
GET /api/users/unknown/path
```

receives the router's custom 404 response.

Be aware that a router-level fallback ends processing for that request unless it explicitly passes control onward.

# 🗁 Testing Router Endpoints

Start the Express server:

```bash
node src/server.js
```

Test the user endpoint:

```bash
curl http://localhost:3000/api/users
```

Test a specific user:

```bash
curl http://localhost:3000/api/users/10
```

Test the product endpoint:

```bash
curl http://localhost:3000/api/products
```

Test the order endpoint:

```bash
curl http://localhost:3000/api/orders
```

Testing each endpoint helps verify that routers are mounted correctly and that their paths resolve as expected.

# 🗁 Common Routing Mistakes

**Forgetting to mount a router**

Creating a router does not automatically make its routes available.

Mount it using `app.use()` or another router's `use()` method.

**Incorrect mount paths**

If a router is mounted at `/api/users`, its internal `/` route becomes `/api/users`, not `/`.

**Forgetting mergeParams**

Nested routers cannot access parent route parameters unless they are configured appropriately with `mergeParams: true`.

**Incorrect route ordering**

A parameterized route may match a more specific route.

Register specific routes before overlapping general routes.

**Using the wrong import path**

Verify relative paths and file extensions when using ECMAScript modules.

**Putting everything in one router**

Large applications benefit from separating routes by resource or feature.

**Excessive router nesting**

Deeply nested routers create complicated URL structures and dependencies.

Use nesting only when the resource relationship justifies it.

# 🗁 Best Practices

* Use `express.Router()` to organize related routes.
* Separate routes by resource or application feature.
* Keep the main application file focused on application configuration and router mounting.
* Use consistent API prefixes such as `/api`.
* Use clear and predictable URL structures.
* Register specific routes before overlapping parameterized routes.
* Use `mergeParams` when nested routers need parent parameters.
* Avoid unnecessary router nesting.
* Separate route definitions from controller and service logic.
* Register router-specific middleware at the appropriate level.
* Use consistent 404 handling.
* Test routers independently and through the complete application.

# 🗁 Practical Exercises

* Create a user router.
* Create a product router.
* Create an order router.
* Mount all routers under `/api`.
* Create GET and POST endpoints inside a router.
* Create a router-level middleware.
* Configure case-sensitive routing.
* Configure strict routing.
* Use `mergeParams` in a nested router.
* Create nested user and post routes.
* Separate routes and controllers into different files.
* Register a router-level 404 handler.
* Mount the same router under two different paths.
* Test all endpoints using curl or Postman.
* Build a modular Express API using multiple routers.

# 🗁 Key Takeaways

* Express routing determines how requests are handled.
* `express.Router()` creates a modular router instance.
* Routers can define HTTP methods, paths, and handlers.
* `app.use()` mounts a router into an application.
* Router paths are combined with their mount paths.
* Routers can register their own middleware.
* `mergeParams: true` exposes parent route parameters to nested routers.
* Multiple routers help organize large applications.
* Route registration order affects request matching.
* Route and controller separation improves maintainability.
* Router-level fallback handlers can provide resource-specific 404 responses.
* A modular routing architecture makes Express applications easier to extend and test.
