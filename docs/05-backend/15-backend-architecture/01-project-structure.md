# Backend Project Structure

Backend project structure defines how source code, configuration, business logic, infrastructure, tests, and other application resources are organized within a backend repository.

A well-organized project structure helps developers:

* Understand the application quickly.
* Locate functionality easily.
* Separate responsibilities.
* Maintain consistent coding conventions.
* Test components independently.
* Collaborate effectively.
* Introduce new features without creating unnecessary complexity.

Project structure is not simply about creating folders. It reflects how an application is divided into responsibilities and how its components interact.

# 🗁 Why Project Structure Matters

Consider a backend application with authentication, users, products, orders, payments, and notifications.

A poorly organized project might look like this:

```text
backend/
  app.js
  server.js
  auth.js
  user.js
  product.js
  order.js
  payment.js
  email.js
  database.js
  helper.js
  utils.js
```

This structure may work initially, but it becomes difficult to understand as functionality grows.

Problems include:

* Unclear responsibility boundaries.
* Mixed business and infrastructure logic.
* Difficult code discovery.
* Increasingly complex imports.
* Difficult testing.
* Poor feature isolation.
* Greater risk of unintended changes.

A structured project separates related functionality and establishes clear responsibilities.

# 🗁 Common Project Organization Approaches

Backend applications commonly use several project organization approaches.

| Approach | Organization principle | Best suited for |
| --- | --- | --- |
| Layer-based | Group files by technical responsibility | Small and medium applications |
| Feature-based | Group files by business feature | Growing applications |
| Modular | Organize functionality into independent modules | Large business applications |
| Hybrid | Combine feature-based and layer-based organization | Applications with multiple domains |

No single structure is appropriate for every project.

The best choice depends on application complexity, team size, framework conventions, and expected growth.

# 🗁 Layer-Based Project Structure

A layer-based structure groups files according to their technical responsibilities.

Example:

```text
backend/
  src/
    controllers/
      auth.controller.js
      user.controller.js
      product.controller.js
      order.controller.js

    services/
      auth.service.js
      user.service.js
      product.service.js
      order.service.js

    repositories/
      user.repository.js
      product.repository.js
      order.repository.js

    models/
      user.model.js
      product.model.js
      order.model.js

    routes/
      auth.routes.js
      user.routes.js
      product.routes.js
      order.routes.js

    middleware/
      authenticate.js
      authorize.js
      error-handler.js

    config/
      database.js
      environment.js

    utils/
      logger.js
      response.js

    app.js
    server.js

  tests/
  package.json
```

Each directory has a specific responsibility.

**Controllers**

Handle incoming requests and construct HTTP responses.

**Services**

Contain application operations and coordinate business workflows.

**Repositories**

Encapsulate database access and persistence operations.

**Models**

Represent database entities or persistence schemas, depending on the technology.

**Routes**

Define API endpoints and connect them to controllers.

**Middleware**

Handle reusable request-processing operations.

**Config**

Contains application configuration.

**Utils**

Contains small, reusable utility functions that do not belong to a specific business module.

Advantages:

* Easy to understand initially.
* Clear technical separation.
* Straightforward for small applications.
* Familiar to many backend developers.

Disadvantages:

* Related files are spread across multiple directories.
* Large folders become difficult to navigate.
* Feature ownership can become unclear.
* Changes to one feature may require modifications across many directories.

# 🗁 Feature-Based Project Structure

A feature-based structure groups files according to business functionality.

Example:

```text
backend/
  src/
    modules/
      auth/
        auth.routes.js
        auth.controller.js
        auth.service.js
        auth.validation.js

      users/
        user.routes.js
        user.controller.js
        user.service.js
        user.repository.js
        user.model.js

      products/
        product.routes.js
        product.controller.js
        product.service.js
        product.repository.js
        product.model.js

      orders/
        order.routes.js
        order.controller.js
        order.service.js
        order.repository.js
        order.model.js

    shared/
      middleware/
      errors/
      utils/

    config/
      database.js
      environment.js

    app.js
    server.js

  tests/
  package.json
```

Each feature contains the files required to implement that functionality.

For example, the `users` module may own:

* User routes.
* User controllers.
* User application services.
* User repositories.
* User validation.
* User persistence models.

Advantages:

* Related files stay together.
* Features are easier to locate.
* Module ownership becomes clearer.
* Changes are more localized.
* Suitable for growing applications.

Disadvantages:

* Shared functionality requires careful placement.
* Modules can become tightly coupled if boundaries are ignored.
* Large modules may need further internal organization.

# 🗁 Modular Project Structure

A modular structure organizes the backend into distinct modules with defined responsibilities and interfaces.

Example:

```text
backend/
  src/
    modules/
      authentication/
      users/
      products/
      inventory/
      orders/
      payments/
      notifications/

    shared/
      errors/
      middleware/
      utilities/

    infrastructure/
      database/
      email/
      storage/
      messaging/
      payment-gateways/

    config/

    app.js
    server.js

  tests/
  package.json
```

Each module should own a clearly defined area of functionality.

For example:

**Users Module**

* User registration.
* User profile management.
* User account status.

**Orders Module**

* Order creation.
* Order validation.
* Order status transitions.

**Payments Module**

* Payment processing.
* Payment confirmation.
* Refund workflows.

**Inventory Module**

* Stock management.
* Stock reservation.
* Inventory adjustments.

Modules should interact through defined interfaces rather than depending unnecessarily on each other's internal implementation.

# 🗁 Hybrid Project Structure

A hybrid approach combines feature-based organization with technical layers inside each module.

Example:

```text
backend/
  src/
    modules/
      users/
        controllers/
        services/
        repositories/
        models/
        routes/
        validations/

      products/
        controllers/
        services/
        repositories/
        models/
        routes/
        validations/

      orders/
        controllers/
        services/
        repositories/
        models/
        routes/
        validations/

    infrastructure/
      database/
      email/
      storage/
      payments/

    shared/
      errors/
      middleware/
      utilities/

    config/

    app.js
    server.js

  tests/
  package.json
```

This approach provides both:

* Feature-level organization.
* Responsibility-based separation within each feature.

It is useful when an application has several substantial business modules.

However, avoid creating many nested directories for modules containing only a few files.

# 🗁 Understanding the Main Backend Components

A well-structured backend commonly separates the following responsibilities.

**Entry Point**

The entry point initializes the application process.

Example:

```javascript
// server.js

import app from "./app.js";

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

**Application Setup**

The application setup configures middleware, routes, and error handling.

```javascript
// app.js

import express from "express";

import userRoutes from "./modules/users/user.routes.js";

const app = express();

app.use(express.json());

app.use("/api/users", userRoutes);

export default app;
```

Keeping application configuration separate from server startup makes integration testing and application initialization easier.

**Routes**

Routes define the available HTTP endpoints.

```javascript
// user.routes.js

import express from "express";

import {
  getUsers,
  getUserById,
} from "./user.controller.js";

const router = express.Router();

router.get("/", getUsers);

router.get("/:id", getUserById);

export default router;
```

**Controllers**

Controllers handle HTTP-specific responsibilities.

```javascript
// user.controller.js

import {
  userService,
} from "./user.service.js";

export const getUsers = async (req, res, next) => {
  try {
    const users = await userService.getAllUsers();

    res.status(200).json({
      data: users,
    });
  } catch (error) {
    next(error);
  }
};
```

**Services**

Services implement application workflows and coordinate business operations.

```javascript
// user.service.js

import {
  userRepository,
} from "./user.repository.js";

export const userService = {
  async getAllUsers() {
    return userRepository.findAll();
  },
};
```

**Repositories**

Repositories encapsulate persistence operations.

```javascript
// user.repository.js

import {
  UserModel,
} from "./user.model.js";

export const userRepository = {
  findAll() {
    return UserModel.find();
  },

  findById(id) {
    return UserModel.findById(id);
  },
};
```

**Models**

Models define the application's persistence representation.

For example, a Mongoose model might look like this:

```javascript
// user.model.js

import mongoose from "mongoose";

const userSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: true,
    },

    email: {
      type: String,
      required: true,
      unique: true,
    },
  },
  {
    timestamps: true,
  }
);

export const UserModel = mongoose.model(
  "User",
  userSchema
);
```

These components work together, but each should remain focused on its own responsibility.

# 🗁 Shared Code Organization

Most backend applications contain functionality used by multiple modules.

Examples include:

* Custom errors.
* Logging.
* Authentication middleware.
* Validation helpers.
* Date utilities.
* Pagination helpers.
* Response formatting.
* Common interfaces.

A shared directory can organize these reusable components.

Example:

```text
shared/
  errors/
    app-error.js
    not-found-error.js

  middleware/
    authenticate.js
    error-handler.js

  utilities/
    logger.js
    pagination.js
    date.js

  constants/
    roles.js
    permissions.js
```

Shared code should represent genuinely reusable functionality.

Avoid turning `shared/` into a dumping ground for code that has no clear ownership.

When functionality belongs to one business domain, keep it inside that module.

# 🗁 Infrastructure Organization

Infrastructure contains technical integrations and implementation details.

Examples:

* Database connections.
* Email providers.
* Object storage clients.
* Payment gateway integrations.
* Message brokers.
* External API clients.
* Cache clients.

Example:

```text
infrastructure/
  database/
    connection.js

  email/
    email-client.js
    email-service.js

  storage/
    s3-client.js
    object-storage.js

  payments/
    stripe-client.js
    payment-gateway.js

  messaging/
    rabbitmq-client.js
```

Keeping infrastructure separate makes it easier to manage external dependencies and replace implementations when necessary.

For example, the application may replace one email provider with another without rewriting its business rules.

# 🗁 Configuration Management

Application configuration should be centralized and separated from business logic.

Common configuration includes:

* Database connection settings.
* Server port.
* JWT settings.
* Storage credentials.
* Email provider settings.
* Cache configuration.
* External API endpoints.

Example:

```text
config/
  environment.js
  database.js
  storage.js
  email.js
```

A basic environment configuration:

```javascript
// environment.js

import "dotenv/config";

export const env = {
  port: Number(process.env.PORT || 3000),

  nodeEnv: process.env.NODE_ENV || "development",

  databaseUrl: process.env.DATABASE_URL,

  jwtSecret: process.env.JWT_SECRET,
};
```

Validate required environment variables during application startup.

Example:

```javascript
const requiredVariables = [
  "DATABASE_URL",
  "JWT_SECRET",
];

for (const variable of requiredVariables) {
  if (!process.env[variable]) {
    throw new Error(
      `Missing environment variable: ${variable}`
    );
  }
}
```

Never commit actual secrets to version control.

Provide an `.env.example` file containing variable names and safe placeholder values.

# 🗁 Test Organization

Tests should be organized so developers can easily understand which components and behaviors they cover.

Two common approaches are centralized tests and colocated tests.

**Centralized test structure**

```text
backend/
  src/
    modules/
      users/
      products/

  tests/
    unit/
      users/
      products/

    integration/
      users/
      products/

    e2e/
      authentication/
      orders/
```

**Colocated test structure**

```text
backend/
  src/
    modules/
      users/
        user.service.js
        user.service.test.js

        user.repository.js
        user.repository.test.js

      products/
        product.service.js
        product.service.test.js
```

Both approaches are valid.

A project can also combine them, placing unit tests near implementation files while keeping broader integration and end-to-end tests in a central test directory.

# 🗁 Naming Conventions

Consistent naming makes projects easier to navigate.

Example conventions:

| File type | Example |
| --- | --- |
| Route | `user.routes.js` |
| Controller | `user.controller.js` |
| Service | `user.service.js` |
| Repository | `user.repository.js` |
| Model | `user.model.js` |
| Validation | `user.validation.js` |
| Middleware | `authenticate.js` |
| Test | `user.service.test.js` |
| Configuration | `database.js` |

Naming conventions differ between ecosystems and teams.

The important requirement is consistency within the project.

Avoid unclear names such as:

* `helper.js`
* `common.js`
* `misc.js`
* `manager.js`
* `data.js`

Prefer names that communicate responsibility.

# 🗁 Managing Imports and Dependencies

As a backend project grows, imports can become difficult to manage.

Example relative imports:

```javascript
import {
  userService,
} from "../../../modules/users/user.service.js";
```

For deeply nested structures, path aliases can improve readability.

For example, a TypeScript project can configure aliases in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@modules/*": ["src/modules/*"],
      "@shared/*": ["src/shared/*"]
    }
  }
}
```

The runtime, test runner, and build tools must also support the configured aliases. TypeScript path mappings alone do not automatically rewrite import paths in emitted JavaScript.

Keep dependencies explicit and avoid circular imports between modules.

# 🗁 Example Complete Backend Structure

The following is a practical hybrid structure for a medium-sized Node.js backend application:

```text
backend/
  src/
    config/
      environment.js
      database.js
      logger.js

    modules/
      auth/
        auth.routes.js
        auth.controller.js
        auth.service.js
        auth.validation.js

      users/
        user.routes.js
        user.controller.js
        user.service.js
        user.repository.js
        user.model.js
        user.validation.js

      products/
        product.routes.js
        product.controller.js
        product.service.js
        product.repository.js
        product.model.js
        product.validation.js

      orders/
        order.routes.js
        order.controller.js
        order.service.js
        order.repository.js
        order.model.js
        order.validation.js

      payments/
        payment.routes.js
        payment.controller.js
        payment.service.js
        payment.repository.js

    infrastructure/
      database/
        connection.js

      email/
        email-client.js

      storage/
        object-storage.js

      payments/
        payment-gateway.js

      messaging/
        message-broker.js

    shared/
      errors/
        app-error.js
        error-handler.js

      middleware/
        authenticate.js
        authorize.js
        validate-request.js

      utilities/
        logger.js
        pagination.js

    app.js
    server.js

  tests/
    unit/
    integration/
    e2e/

  scripts/
    seed.js
    migrate.js

  docs/
    api.md
    architecture.md

  .env.example
  .gitignore
  .prettierrc
  eslint.config.js
  package.json
  package-lock.json
  README.md
```

This structure separates:

* Business modules.
* Shared functionality.
* Infrastructure integrations.
* Application configuration.
* Automated tests.
* Operational scripts.
* Project documentation.

It is a starting point rather than a mandatory template.

# 🗁 Project Structure as an Architectural Decision

Folder organization should reflect architectural boundaries.

For example, placing all payment-related code inside a `payments/` module does not automatically create a properly isolated payment domain.

A module should also define:

* What functionality it owns.
* What data it controls.
* Which operations it exposes.
* Which other modules it depends on.
* Which dependencies it must not access directly.

A well-organized folder structure supports architecture, but it cannot replace architectural rules.

# 🗁 Common Project Structure Mistakes

| Mistake | Consequence | Better approach |
| --- | --- | --- |
| One giant controller directory | Difficult feature discovery | Organize by business module |
| Excessive folder nesting | Navigation becomes cumbersome | Keep structure proportional to complexity |
| Generic `utils` directory for everything | Unclear ownership | Place domain-specific logic inside its module |
| Business logic inside controllers | Difficult testing and reuse | Move workflows into application services |
| Database queries everywhere | Tight persistence coupling | Centralize persistence operations |
| Circular module dependencies | Fragile initialization and difficult testing | Define clear dependency boundaries |
| Mixing configuration with business logic | Harder environment management | Centralize configuration |
| No test organization | Difficult test discovery | Establish consistent test conventions |
| Creating empty folders prematurely | Unnecessary project complexity | Add structure as requirements emerge |
| Ignoring naming consistency | Poor readability | Adopt project-wide naming conventions |

# 🗁 Best Practices

* Choose an organization strategy appropriate to the application's size.
* Group related functionality together.
* Separate HTTP handling from business operations.
* Keep database access in well-defined persistence components.
* Centralize application configuration.
* Separate infrastructure integrations from business logic.
* Establish clear module ownership.
* Keep shared code focused and reusable.
* Use consistent naming conventions.
* Organize tests intentionally.
* Avoid circular dependencies.
* Document important project conventions.
* Avoid excessive abstraction and unnecessary directories.
* Refactor the structure as the application grows.

# 🗁 Practical Exercises

* Create a basic Node.js backend directory structure.
* Organize an existing API using layer-based architecture.
* Refactor the same API into feature-based modules.
* Create separate authentication, users, products, and orders modules.
* Extract database access into repositories.
* Move external integrations into an infrastructure directory.
* Centralize environment configuration.
* Add unit, integration, and end-to-end test directories.
* Configure import aliases in a TypeScript project.
* Identify and remove circular dependencies.
* Write a project structure guide for your repository.
* Compare layer-based and feature-based organization using the same application.

# 🗁 Key Takeaways

* Project structure defines how backend code and resources are organized.
* Layer-based organization separates technical responsibilities.
* Feature-based organization groups related business functionality.
* Modular structures establish clearer boundaries between application areas.
* Hybrid structures combine feature organization with internal layers.
* Controllers, services, repositories, and models have distinct responsibilities.
* Shared functionality should remain focused.
* Infrastructure integrations should be separated from business rules.
* Configuration and tests need deliberate organization.
* A good folder structure supports architecture but does not automatically guarantee it.
* Project organization should evolve with application complexity.

# 🗁 Further Reading

* Node.js Documentation: <https://nodejs.org/docs/latest/api/>
* Express Documentation: <https://expressjs.com/>
* NestJS Documentation: <https://docs.nestjs.com/>
* Martin Fowler — Presentation Domain Data Layering: <https://martinfowler.com/bliki/PresentationDomainDataLayering.html>
* Microsoft — Common Web Application Architectures: <https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures>
* Google TypeScript Style Guide: <https://google.github.io/styleguide/tsguide.html>
