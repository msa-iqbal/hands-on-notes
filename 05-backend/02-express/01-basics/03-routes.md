# Express.js Routes

Routing is one of the fundamental features of Express.js.

A route defines how an application responds to an incoming HTTP request based on its HTTP method and URL path.

For example, an application may provide different responses for:

* `GET /users` — Retrieve users.
* `GET /users/10` — Retrieve a specific user.
* `POST /users` — Create a user.
* `PUT /users/10` — Replace a user.
* `PATCH /users/10` — Partially update a user.
* `DELETE /users/10` — Delete a user.

Express provides a simple routing interface that makes it easy to build APIs and web applications.

# 🗁 What Is Routing?

Routing determines how an application handles incoming requests.

An HTTP request contains information such as:

* HTTP method.
* URL path.
* Headers.
* Query parameters.
* Request body.

Express uses the HTTP method and route path to identify matching route handlers.

Example:

```javascript
import express from "express";

const app = express();

app.get("/", (request, response) => {
  response.send("Home Page");
});

app.get("/about", (request, response) => {
  response.send("About Page");
});

app.get("/contact", (request, response) => {
  response.send("Contact Page");
});

app.listen(3000);
```

Each route responds to a different URL path.

| HTTP Method | URL | Response |
| --- | --- | --- |
| GET | `/` | Home Page |
| GET | `/about` | About Page |
| GET | `/contact` | Contact Page |

# 🗁 Understanding Route Structure

An Express route generally consists of:

```javascript
app.METHOD(PATH, HANDLER);
```

Each part has a specific responsibility.

| Part | Meaning |
| --- | --- |
| `app` | Express application instance |
| `METHOD` | HTTP method |
| `PATH` | URL path or route pattern |
| `HANDLER` | Function executed when the route matches |

Example:

```javascript
app.get("/users", (request, response) => {
  response.send("Users");
});
```

Here:

* `app` is the Express application.
* `get` defines a GET route.
* `/users` is the route path.
* The callback handles the request.

# 🗁 Understanding HTTP Route Methods

Express provides methods corresponding to HTTP methods.

| Express Method | HTTP Method | Purpose |
| --- | --- | --- |
| `app.get()` | GET | Retrieve resources |
| `app.post()` | POST | Create or submit resources |
| `app.put()` | PUT | Replace a resource |
| `app.patch()` | PATCH | Partially update a resource |
| `app.delete()` | DELETE | Delete a resource |
| `app.options()` | OPTIONS | Handle supported communication options |
| `app.head()` | HEAD | Handle requests without a response body |
| `app.all()` | Any method | Match all HTTP methods for a path |

Example:

```javascript
import express from "express";

const app = express();

app.get("/users", (request, response) => {
  response.send("GET request");
});

app.post("/users", (request, response) => {
  response.send("POST request");
});

app.put("/users/:id", (request, response) => {
  response.send("PUT request");
});

app.patch("/users/:id", (request, response) => {
  response.send("PATCH request");
});

app.delete("/users/:id", (request, response) => {
  response.send("DELETE request");
});

app.listen(3000);
```

The same URL path can have different handlers depending on the HTTP method.

# 🗁 Understanding GET Routes

GET routes are commonly used to retrieve information.

Example:

```javascript
app.get("/users", (request, response) => {
  response.json({
    users: [
      { id: 1, name: "John" },
      { id: 2, name: "Alice" },
    ],
  });
});
```

Request:

```http
GET /users
```

Response:

```json
{
  "users": [
    { "id": 1, "name": "John" },
    { "id": 2, "name": "Alice" }
  ]
}
```

GET requests should not perform operations that change server-side resource state.

# 🗁 Understanding POST Routes

POST routes are commonly used to create resources or submit data for processing.

Example:

```javascript
app.post("/users", (request, response) => {
  response.status(201).json({
    message: "User created",
  });
});
```

A POST request might contain:

```json
{
  "name": "John",
  "email": "john@example.com"
}
```

For Express to parse JSON request bodies, register JSON middleware:

```javascript
app.use(express.json());
```

Without the appropriate body-parsing middleware, `request.body` may be undefined.

# 🗁 Understanding PUT Routes

PUT is commonly used to replace a resource with a new representation.

Example:

```javascript
app.put("/users/:id", (request, response) => {
  response.json({
    message: "User replaced",
    id: request.params.id,
  });
});
```

A PUT request generally represents the complete desired state of the resource.

For example:

```json
{
  "name": "John",
  "email": "john@example.com",
  "role": "admin"
}
```

The actual replacement behavior depends on the application's implementation.

# 🗁 Understanding PATCH Routes

PATCH is commonly used to apply a partial update to an existing resource.

Example:

```javascript
app.patch("/users/:id", (request, response) => {
  response.json({
    message: "User updated",
    id: request.params.id,
  });
});
```

A PATCH request might contain only the fields that need to change:

```json
{
  "role": "admin"
}
```

Unlike a typical PUT replacement, PATCH does not require the client to send the entire resource representation.

# 🗁 Understanding DELETE Routes

DELETE routes are used to remove resources.

Example:

```javascript
app.delete("/users/:id", (request, response) => {
  response.json({
    message: "User deleted",
    id: request.params.id,
  });
});
```

Request:

```http
DELETE /users/10
```

The application should verify that the resource exists and that the caller is authorized to delete it.

# 🗁 Understanding app.all()

The `app.all()` method matches all HTTP methods for a specified path.

Example:

```javascript
app.all("/maintenance", (request, response) => {
  response.status(503).json({
    message: "Service temporarily unavailable",
  });
});
```

This route can handle GET, POST, PUT, PATCH, DELETE, and other HTTP methods for `/maintenance`.

It is useful for shared behavior that should apply regardless of the HTTP method.

# 🗁 Understanding Route Matching

Express checks registered routes and middleware in registration order.

When a request matches a route, its handler executes.

Example:

```javascript
app.get("/users", (request, response) => {
  response.send("Users route");
});

app.get("/products", (request, response) => {
  response.send("Products route");
});
```

A request to `/users` matches the first route.

A request to `/products` matches the second route.

If a handler sends a response, Express normally finishes processing that request unless the handler explicitly passes control onward.

# 🗁 Understanding Route Order

Route registration order matters, especially when defining overlapping paths.

Consider:

```javascript
app.get("/users/:id", (request, response) => {
  response.send(`User ID: ${request.params.id}`);
});

app.get("/users/profile", (request, response) => {
  response.send("User Profile");
});
```

The first route can match `/users/profile`, treating `profile` as the `id` parameter.

The second route may therefore never execute for that request.

A better order is:

```javascript
app.get("/users/profile", (request, response) => {
  response.send("User Profile");
});

app.get("/users/:id", (request, response) => {
  response.send(`User ID: ${request.params.id}`);
});
```

Register more specific routes before broader parameterized routes when they could overlap.

# 🗁 Understanding Route Handlers

A route handler is a callback function that processes a matching request.

Example:

```javascript
app.get("/products", (request, response) => {
  response.json({
    products: [],
  });
});
```

A handler receives three important arguments:

| Argument | Purpose |
| --- | --- |
| `request` | Contains incoming request information |
| `response` | Provides methods for sending a response |
| `next` | Passes control to subsequent middleware or error handling |

Example using `next`:

```javascript
app.get("/example", (request, response, next) => {
  console.log("Route handler executed");

  next();
});
```

Calling `next()` passes control to the next matching handler or middleware.

If no subsequent handler sends a response, the request may remain unfinished.

# 🗁 Using Multiple Route Handlers

Express allows multiple callback functions to be registered for a single route.

Example:

```javascript
app.get(
  "/dashboard",
  (request, response, next) => {
    console.log("Authentication check");

    next();
  },
  (request, response) => {
    response.send("Dashboard");
  }
);
```

The first handler executes and calls `next()`.

The second handler sends the response.

This pattern is useful for separating request checks from the final route operation.

# 🗁 Understanding next()

The `next()` function passes control to the next applicable handler.

Example:

```javascript
app.get(
  "/users",
  (request, response, next) => {
    console.log("First handler");

    next();
  },
  (request, response, next) => {
    console.log("Second handler");

    next();
  },
  (request, response) => {
    response.send("Final handler");
  }
);
```

Expected terminal output:

```text
First handler
Second handler
```

Expected HTTP response:

```text
Final handler
```

Express also supports special uses of `next()`:

| Expression | Behavior |
| --- | --- |
| `next()` | Passes control to the next handler |
| `next(error)` | Transfers control to error-handling middleware |
| `next("route")` | Skips the remaining callbacks for the current route and continues route matching |

`next("route")` is supported in route handlers defined through `app.METHOD()` or `router.METHOD()`.

# 🗁 Understanding Route Chaining with app.route()

The `app.route()` method allows multiple HTTP methods to be defined for the same URL path.

Example:

```javascript
app.route("/users")
  .get((request, response) => {
    response.send("Get users");
  })
  .post((request, response) => {
    response.send("Create user");
  })
  .put((request, response) => {
    response.send("Replace users resource");
  });
```

This keeps related route definitions together.

Another example:

```javascript
app.route("/users/:id")
  .get((request, response) => {
    response.send(`Get user ${request.params.id}`);
  })
  .patch((request, response) => {
    response.send(`Update user ${request.params.id}`);
  })
  .delete((request, response) => {
    response.send(`Delete user ${request.params.id}`);
  });
```

This approach is useful when multiple HTTP methods operate on the same resource path.

# 🗁 Understanding Route Paths

Express route paths determine which URL paths can match a request.

Simple route path:

```javascript
app.get("/about", (request, response) => {
  response.send("About page");
});
```

Root route:

```javascript
app.get("/", (request, response) => {
  response.send("Home page");
});
```

Nested route:

```javascript
app.get("/api/users", (request, response) => {
  response.send("Users API");
});
```

Parameterized route:

```javascript
app.get("/users/:id", (request, response) => {
  response.send(request.params.id);
});
```

Express 5 uses updated route path syntax compared with Express 4.

For modern Express 5 applications, avoid relying on older string-pattern syntax from Express 4 tutorials. Use explicit routes, parameters, and regular expressions where appropriate.

# 🗁 Understanding Case Sensitivity

Express route matching is case-insensitive by default.

For example, these paths normally match the same route:

```text
/users
/Users
/USERS
```

You can enable case-sensitive routing:

```javascript
app.enable("case sensitive routing");
```

After enabling this setting, route path capitalization matters.

For example:

```text
/users
/Users
```

are treated as different paths.

# 🗁 Understanding Trailing Slashes

Express normally ignores trailing slashes during route matching.

For example, these URLs can match the same route:

```text
/users
/users/
```

You can configure strict routing:

```javascript
app.enable("strict routing");
```

With strict routing enabled, a trailing slash becomes significant.

For example:

```text
/users
/users/
```

are treated as different route paths.

Choose a consistent URL convention for your API.

# 🗁 Handling Unmatched Routes

If no registered route or middleware sends a response, Express eventually returns a default 404 response.

For a custom JSON API response, register a fallback handler after all application routes.

Example:

```javascript
app.get("/", (request, response) => {
  response.send("Home page");
});

app.use((request, response) => {
  response.status(404).json({
    message: "Route not found",
    path: request.originalUrl,
  });
});
```

The fallback middleware should be registered after the routes it is intended to cover.

It should not be placed before routes that need to execute.

# 🗁 Building a Simple Users API

The following example combines several HTTP methods.

```javascript
import express from "express";

const app = express();

app.use(express.json());

const users = [
  { id: 1, name: "John" },
  { id: 2, name: "Alice" },
];

app.get("/users", (request, response) => {
  response.json(users);
});

app.get("/users/:id", (request, response) => {
  const user = users.find(
    (item) => item.id === Number(request.params.id)
  );

  if (!user) {
    return response.status(404).json({
      message: "User not found",
    });
  }

  response.json(user);
});

app.post("/users", (request, response) => {
  const user = {
    id: Date.now(),
    name: request.body.name,
  };

  users.push(user);

  response.status(201).json(user);
});

app.patch("/users/:id", (request, response) => {
  const user = users.find(
    (item) => item.id === Number(request.params.id)
  );

  if (!user) {
    return response.status(404).json({
      message: "User not found",
    });
  }

  if (typeof request.body.name === "string") {
    user.name = request.body.name;
  }

  response.json(user);
});

app.delete("/users/:id", (request, response) => {
  const index = users.findIndex(
    (item) => item.id === Number(request.params.id)
  );

  if (index === -1) {
    return response.status(404).json({
      message: "User not found",
    });
  }

  users.splice(index, 1);

  response.status(204).end();
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

This example uses an in-memory array, so data disappears when the server restarts.

A production API should use persistent storage and validate incoming data.

# 🗁 Testing Express Routes

You can test Express routes using curl.

Retrieve users:

```bash
curl http://localhost:3000/users
```

Retrieve one user:

```bash
curl http://localhost:3000/users/1
```

Create a user:

```bash
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Michael"}'
```

Update a user:

```bash
curl -X PATCH http://localhost:3000/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"David"}'
```

Delete a user:

```bash
curl -X DELETE http://localhost:3000/users/1
```

These commands demonstrate how different HTTP methods interact with Express routes.

# 🗁 Common Routing Mistakes

**Using the wrong HTTP method**

A route registered with `app.get()` does not handle a normal POST request.

Register the correct method for the intended operation.

**Registering routes in the wrong order**

A broad parameterized route may match a more specific URL.

Place specific routes before overlapping general routes.

**Forgetting to send a response**

A handler that neither sends a response nor passes control onward can leave a request pending.

**Calling next() after sending a response**

Once a response has been completed, passing control to another handler may cause errors or unexpected behavior.

**Registering fallback middleware too early**

A 404 handler placed before application routes can prevent those routes from executing.

Register fallback handling after normal routes.

**Confusing route paths and query strings**

The route path identifies the endpoint.

Query strings provide additional request parameters.

For example:

```text
/users?page=2&limit=10
```

The route path is `/users`, while `page` and `limit` are query parameters.

# 🗁 Best Practices

* Use HTTP methods according to their intended semantics.
* Keep route definitions clear and consistent.
* Prefer resource-oriented URL structures for REST APIs.
* Register specific routes before overlapping parameterized routes.
* Group related HTTP methods with `app.route()` where useful.
* Use `express.Router()` to organize larger route collections.
* Register JSON parsing middleware before routes that need request bodies.
* Validate request data before processing it.
* Return appropriate HTTP status codes.
* Handle unmatched routes with a consistent 404 response.
* Avoid placing complex business logic directly inside route handlers.
* Use centralized error handling.
* Keep route registration order intentional.

# 🗁 Practical Exercises

* Create a home route using `app.get()`.
* Create an about route.
* Create GET and POST routes for `/users`.
* Create a PUT route for replacing a user.
* Create a PATCH route for updating a user.
* Create a DELETE route for deleting a user.
* Register an `app.all()` route.
* Create multiple handlers for a single route.
* Experiment with `next()`.
* Use `next("route")` to skip a route handler chain.
* Group HTTP methods using `app.route()`.
* Test route registration order with overlapping paths.
* Enable case-sensitive routing.
* Enable strict routing.
* Implement a custom 404 handler.
* Build a complete in-memory CRUD API.
* Test every endpoint using curl or Postman.

# 🗁 Key Takeaways

* Routing determines how Express responds to HTTP requests.
* Routes are generally defined using `app.METHOD(PATH, HANDLER)`.
* Express supports common HTTP methods such as GET, POST, PUT, PATCH, and DELETE.
* Multiple HTTP methods can use the same URL path.
* Route handlers process matching requests.
* `next()` passes control to subsequent handlers.
* `next(error)` transfers control to error handling.
* `next("route")` skips the remaining callbacks of the current route.
* `app.route()` groups multiple methods for one path.
* Route registration order affects matching behavior.
* Express 5 uses updated route path syntax.
* Custom 404 handling should be registered after normal routes.
* Clear routing organization makes APIs easier to maintain.
