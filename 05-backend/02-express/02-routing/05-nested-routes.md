# Express.js Nested Routes

Nested routes allow you to organize related endpoints into hierarchical route structures.

They are especially useful when one resource belongs to or depends on another resource.

For example, an application may have users and orders:

```text
/users
/users/:userId
/users/:userId/orders
/users/:userId/orders/:orderId
```

Here, orders are associated with a particular user.

Instead of defining every endpoint in one large router, you can create separate routers and mount them inside one another.

Express supports this through `express.Router()` and router mounting.

# 🗁 Understanding Nested Routes

A nested route is a route mounted inside another route or router.

Consider this structure:

```text
src/
├── routes/
│   ├── user.routes.js
│   └── order.routes.js
└── app.js
```

The user router handles user-related endpoints.

The order router handles order-related endpoints.

The order router can be mounted inside the user router.

**user.routes.js**

```javascript
import express from "express";
import orderRouter from "./order.routes.js";

const router = express.Router();

router.get("/", (req, res) => {
  res.json({
    message: "All users",
  });
});

router.get("/:userId", (req, res) => {
  res.json({
    message: "User details",
    userId: req.params.userId,
  });
});

router.use("/:userId/orders", orderRouter);

export default router;
```

**order.routes.js**

```javascript
import express from "express";

const router = express.Router({
  mergeParams: true,
});

router.get("/", (req, res) => {
  res.json({
    message: "User orders",
    userId: req.params.userId,
  });
});

router.get("/:orderId", (req, res) => {
  res.json({
    message: "Order details",
    userId: req.params.userId,
    orderId: req.params.orderId,
  });
});

export default router;
```

**app.js**

```javascript
import express from "express";
import userRouter from "./routes/user.routes.js";

const app = express();

app.use("/api/users", userRouter);

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

The resulting endpoints are:

| HTTP method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/users` | Retrieve users |
| GET | `/api/users/:userId` | Retrieve a user |
| GET | `/api/users/:userId/orders` | Retrieve a user's orders |
| GET | `/api/users/:userId/orders/:orderId` | Retrieve a specific user order |

The nested router keeps order-related route definitions separate from user-related route definitions.

# 🗁 Understanding Route Path Composition

Express combines the paths from each router mount.

Consider the following mounting hierarchy:

```javascript
app.use("/api", apiRouter);
```

Inside `api.routes.js`:

```javascript
apiRouter.use("/users", userRouter);
```

Inside `user.routes.js`:

```javascript
userRouter.use("/:userId/orders", orderRouter);
```

Inside `order.routes.js`:

```javascript
orderRouter.get("/:orderId", handler);
```

The complete endpoint becomes:

```text
/api/users/:userId/orders/:orderId
```

Each router contributes part of the final URL.

This approach makes large route structures easier to understand and maintain.

# 🗁 Understanding mergeParams

When a router is mounted inside another router, parent route parameters are not automatically available in the child router.

Consider:

```javascript
userRouter.use("/:userId/orders", orderRouter);
```

The parent router defines `userId`.

The child router needs this value to identify which user's orders should be retrieved.

Create the child router with:

```javascript
const orderRouter = express.Router({
  mergeParams: true,
});
```

Now the child router can access:

```javascript
req.params.userId
```

Without `mergeParams: true`, the child router does not automatically inherit the parent's route parameters.

**Example**

```javascript
orderRouter.get("/", (req, res) => {
  res.json({
    userId: req.params.userId,
  });
});
```

Request:

```text
GET /api/users/42/orders
```

Response:

```json
{
  "userId": "42"
}
```

The parameter is available because parameter merging is enabled.

# 🗁 Understanding Multiple Levels of Nesting

Nested routers can contain other nested routers.

For example:

```text
/api
└── /users
    └── /:userId
        └── /orders
            └── /:orderId
                └── /items
```

The resulting endpoint might be:

```text
GET /api/users/42/orders/100/items
```

A corresponding router structure could be:

```text
src/
├── routes/
│   ├── api.routes.js
│   ├── user.routes.js
│   ├── order.routes.js
│   └── item.routes.js
└── app.js
```

**item.routes.js**

```javascript
import express from "express";

const router = express.Router({
  mergeParams: true,
});

router.get("/", (req, res) => {
  res.json({
    userId: req.params.userId,
    orderId: req.params.orderId,
    message: "Order items",
  });
});

export default router;
```

**order.routes.js**

```javascript
import express from "express";
import itemRouter from "./item.routes.js";

const router = express.Router({
  mergeParams: true,
});

router.get("/", (req, res) => {
  res.json({
    userId: req.params.userId,
    message: "User orders",
  });
});

router.use("/:orderId/items", itemRouter);

export default router;
```

**user.routes.js**

```javascript
import express from "express";
import orderRouter from "./order.routes.js";

const router = express.Router({
  mergeParams: true,
});

router.get("/", (req, res) => {
  res.json({
    message: "All users",
  });
});

router.use("/:userId/orders", orderRouter);

export default router;
```

**api.routes.js**

```javascript
import express from "express";
import userRouter from "./user.routes.js";

const router = express.Router();

router.use("/users", userRouter);

export default router;
```

**app.js**

```javascript
import express from "express";
import apiRouter from "./routes/api.routes.js";

const app = express();

app.use("/api", apiRouter);

app.listen(3000);
```

Request:

```text
GET /api/users/42/orders/100/items
```

Response:

```json
{
  "userId": "42",
  "orderId": "100",
  "message": "Order items"
}
```

Notice that each child router enables `mergeParams` when it needs parameters from its parent.

# 🗁 Understanding Parent and Child Resources

Nested routes are useful when a child resource belongs to a parent resource.

Examples:

| Parent resource | Child resource | Example endpoint |
| --- | --- | --- |
| Users | Orders | `/users/:userId/orders` |
| Users | Addresses | `/users/:userId/addresses` |
| Products | Reviews | `/products/:productId/reviews` |
| Posts | Comments | `/posts/:postId/comments` |
| Projects | Tasks | `/projects/:projectId/tasks` |
| Organizations | Members | `/organizations/:organizationId/members` |

A nested endpoint communicates the relationship between resources.

For example:

```text
GET /api/posts/15/comments
```

This endpoint requests comments belonging to post `15`.

# 🗁 Understanding Nested Routes and Resource Ownership

A nested URL expresses a resource relationship, but it does not automatically enforce ownership or authorization.

Consider:

```text
GET /api/users/42/orders/100
```

A server should verify that order `100` actually belongs to user `42` and that the authenticated requester is authorized to access it.

A simplified example:

```javascript
router.get("/:orderId", async (req, res, next) => {
  try {
    const userId = req.params.userId;
    const orderId = req.params.orderId;

    const order = await orderService.findById(orderId);

    if (!order || order.userId !== userId) {
      return res.status(404).json({
        message: "Order not found",
      });
    }

    res.json({
      data: order,
    });
  } catch (error) {
    next(error);
  }
});
```

This example assumes an `orderService` that retrieves an order from the application's data layer.

In production, ownership checks should use trusted authenticated identity and the appropriate authorization policy. Never rely only on a user ID supplied in the URL.

# 🗁 Understanding Nested Routes vs Flat Routes

Not every related resource needs a deeply nested endpoint.

A nested design:

```text
GET /api/users/42/orders
GET /api/users/42/orders/100
```

A flatter design:

```text
GET /api/orders
GET /api/orders/100
```

The flatter design can still represent the same relationship through query parameters, response data, or database relationships.

| Consideration | Nested routes | Flat routes |
| --- | --- | --- |
| Resource relationship | Explicit in URL | Often represented elsewhere |
| URL length | Can become long | Usually shorter |
| Parent context | Available through route hierarchy | Must be supplied or resolved |
| Reusability | May couple child routes to parent paths | Often easier to access independently |
| Best suited for | Strong parent-child relationships | Independently addressable resources |

A practical API can use both approaches.

For example:

```text
GET /api/users/42/orders
GET /api/orders/100
```

The first endpoint retrieves orders belonging to a user.

The second retrieves a specific order independently.

# 🗁 Avoiding Deeply Nested Routes

Deeply nested routes can become difficult to read and maintain.

For example:

```text
/api/organizations/10/departments/20/teams/30/members/40/tasks
```

This URL contains several levels of resource relationships.

A simpler alternative might be:

```text
/api/tasks?memberId=40
```

Or:

```text
/api/members/40/tasks
```

Choose nesting based on the actual resource relationship and API requirements.

A useful guideline is to keep URLs reasonably shallow and avoid adding parent identifiers that do not contribute meaningful context.

# 🗁 Understanding Middleware in Nested Routers

Middleware can be registered at different levels of a nested route hierarchy.

For example:

```javascript
const userRouter = express.Router();
const orderRouter = express.Router({
  mergeParams: true,
});

userRouter.use(authenticate);
userRouter.use("/:userId/orders", orderRouter);

orderRouter.use(authorizeUserAccess);
```

The request processing flow is conceptually:

```text
Incoming request
       |
       v
Express application
       |
       v
User router
       |
       v
Authentication middleware
       |
       v
Order router
       |
       v
Authorization middleware
       |
       v
Order route handler
       |
       v
HTTP response
```

Middleware executes according to registration order and the route path being matched.

This allows each router to apply its own responsibilities without duplicating middleware across every endpoint.

# 🗁 Common Nested Routing Mistakes

**Forgetting mergeParams**

The child router cannot automatically access parent route parameters unless parameter merging is enabled.

**Mounting a router at the wrong path**

Incorrect mount paths produce unexpected endpoint URLs.

Always calculate the complete path from the application's mount point through every nested router.

**Over-nesting resources**

Excessive nesting makes APIs harder to understand and maintain.

Prefer shallow resource hierarchies when they communicate the relationship clearly.

**Mixing unrelated responsibilities**

Keep each router focused on a particular resource or feature.

Avoid putting unrelated user, product, and payment endpoints into one router.

**Assuming nesting provides authorization**

A nested URL does not prove that a resource belongs to the specified parent.

Verify ownership and permissions in the application logic.

**Forgetting mergeParams in intermediate routers**

In a multi-level hierarchy, an intermediate router that needs to pass inherited parameters to its child should also be configured appropriately.

# 🗁 Best Practices

* Organize routers around resources or application features.
* Use nested routes when a genuine parent-child relationship exists.
* Keep route hierarchies reasonably shallow.
* Enable `mergeParams` when child routers need parent parameters.
* Use consistent URL naming conventions.
* Keep business logic outside route definitions.
* Apply authentication and authorization at the appropriate levels.
* Validate all route parameters.
* Verify resource ownership independently of URL structure.
* Use flat endpoints when resources need independent access.
* Keep route mounting and application configuration easy to follow.

# 🗁 Practical Exercises

* Create a user router with a nested order router.
* Implement `GET /api/users/:userId/orders`.
* Implement `GET /api/users/:userId/orders/:orderId`.
* Enable `mergeParams` and access the parent user ID.
* Create a nested comments router under posts.
* Create a three-level router hierarchy.
* Add authentication middleware to a parent router.
* Add resource-specific authorization middleware to a child router.
* Validate parent and child route parameters.
* Compare nested and flat API designs for the same resources.
* Implement an ownership check before returning a nested resource.
* Refactor a large router into smaller nested modules.

# 🗁 Key Takeaways

* Nested routes organize related endpoints into hierarchical structures.
* Express supports nesting through `express.Router()` and router mounting.
* Express combines mount paths to produce complete endpoint URLs.
* `mergeParams: true` makes parent route parameters available to child routers.
* Intermediate routers may also need parameter merging.
* Nested URLs communicate relationships between resources.
* Nesting does not automatically enforce authorization or resource ownership.
* Deeply nested URLs can make APIs difficult to maintain.
* Use nested routes when they improve clarity, not simply because resources are related.
* Combine nested and flat routes when an API benefits from both patterns.
