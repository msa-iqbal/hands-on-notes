# Schema Validation

Schema validation is the process of checking incoming data against a predefined structure and a set of validation rules.

A schema describes:

* Which properties are allowed.
* Which properties are required.
* Expected data types.
* Minimum and maximum values.
* String formats and constraints.
* Array and object structures.
* Nested validation rules.
* Whether unknown properties are accepted or rejected.

For example, a user registration schema might look like this:

```javascript
const userSchema = {
  name: "string",
  email: "string",
  age: "number",
  password: "string",
};
```

This describes the expected structure, but it does not yet define all the validation rules.

A more complete schema would specify that:

* `name` is required and must contain at least two characters.
* `email` is required and must have an acceptable email format.
* `age` is required and must be an integer within an accepted range.
* `password` is required and must satisfy the application's password policy.
* Unknown properties are rejected.

Schema validation provides a reusable and consistent way to enforce these requirements.

# 🗁 Why Schema Validation Matters

Without a schema validation system, developers often write manual checks inside every route or controller.

Example:

```javascript
app.post("/api/users", (req, res) => {
  const { name, email, age } = req.body;

  if (typeof name !== "string") {
    return res.status(400).json({
      message: "Invalid name",
    });
  }

  if (typeof email !== "string") {
    return res.status(400).json({
      message: "Invalid email",
    });
  }

  if (!Number.isInteger(age)) {
    return res.status(400).json({
      message: "Invalid age",
    });
  }

  // Continue processing...
});
```

This approach becomes difficult to maintain as the application grows.

Schema validation provides several advantages:

* Centralized validation rules.
* Reusable schemas.
* Consistent error reporting.
* Nested object validation.
* Better maintainability.
* Reduced duplication.
* Easier testing.
* Improved API contract enforcement.

# 🗁 Schema Structure

A schema represents the expected structure of a data object.

Consider this registration payload:

```json
{
  "name": "Muhammad",
  "email": "muhammad@example.com",
  "age": 25,
  "address": {
    "city": "Dhaka",
    "country": "Bangladesh"
  },
  "interests": [
    "programming",
    "networking"
  ]
}
```

Its schema should describe both top-level and nested properties.

Conceptually:

```text
User
├── name: string
├── email: string
├── age: integer
├── address: object
│   ├── city: string
│   └── country: string
└── interests: array<string>
```

A schema can also define constraints:

```text
name:
  required
  string
  minimum length: 2
  maximum length: 100

email:
  required
  valid email format

age:
  required
  integer
  minimum: 18
  maximum: 120

interests:
  array
  maximum items: 10
  each item must be a string
```

# 🗁 Required, Optional, and Nullable Properties

Schema validation distinguishes between required, optional, and nullable values.

**Required**

The property must exist and satisfy its validation rules.

```javascript
{
  name: "Muhammad"
}
```

A missing `name` is invalid when the schema requires it.

**Optional**

The property may be omitted.

```javascript
{
  name: "Muhammad"
}
```

An optional `phone` property does not need to be included.

However, optional does not automatically mean that `null` is accepted.

**Nullable**

The property is allowed to contain `null`.

```javascript
{
  name: "Muhammad",
  phone: null
}
```

The distinction is important:

| Property definition | Missing | `null` | Valid value |
| --- | --- | --- | --- |
| Required | Rejected | Depends on type | Accepted |
| Optional | Accepted | Depends on type | Accepted |
| Nullable | Depends on requiredness | Accepted | Accepted |
| Optional and nullable | Accepted | Accepted | Accepted |

For example, a PATCH endpoint might allow a user to omit `phone` when they do not want to change it, while explicitly sending `null` means they want to clear it.

# 🗁 Schema Validation vs TypeScript Types

TypeScript provides compile-time type checking.

Example:

```typescript
interface User {
  name: string;
  email: string;
  age: number;
}
```

This helps developers write type-safe application code.

However, TypeScript types are erased during compilation.

They do not automatically validate external data at runtime.

For example:

```typescript
interface User {
  name: string;
  age: number;
}

const user = JSON.parse(
  '{"name":"Muhammad","age":"invalid"}'
) as User;
```

The assertion tells TypeScript to treat the value as a `User`, but it does not verify the actual data.

The runtime value still contains:

```javascript
{
  name: "Muhammad",
  age: "invalid"
}
```

A runtime schema validator solves this problem by checking the actual value.

The distinction:

| TypeScript types | Runtime schema validation |
| --- | --- |
| Compile-time checking | Runtime checking |
| Helps developers | Validates actual data |
| Erased during compilation | Executes validation logic |
| Does not validate JSON | Can validate JSON |
| Useful for internal contracts | Useful at external boundaries |

The two approaches complement each other rather than replace each other.

# 🗁 Choosing a Schema Validation Library

Common JavaScript and TypeScript schema validation libraries include:

* Zod.
* Joi.
* class-validator.
* Ajv.
* Valibot.

They provide different APIs and design approaches.

| Library | Main approach | Common use |
| --- | --- | --- |
| Zod | TypeScript-friendly schemas | TypeScript applications |
| Joi | Declarative validation schemas | Node.js applications |
| class-validator | Decorator-based validation | NestJS applications |
| Ajv | JSON Schema validation | JSON APIs and high-performance validation |
| Valibot | Modular schema validation | TypeScript applications |

Choose a library based on:

* Framework compatibility.
* TypeScript support.
* JSON Schema requirements.
* Performance requirements.
* Existing project conventions.
* Error formatting requirements.
* Long-term maintainability.

The following examples use Zod to demonstrate schema validation.

# 🗁 Installing Zod

Install Zod:

```bash
npm install zod
```

For a TypeScript project, Zod provides TypeScript type inference directly from schemas.

Example project structure:

```text
src/
├── schemas/
│   └── user.schema.js
├── routes/
│   └── user.routes.js
├── middleware/
│   └── validate.js
└── app.js
```

# 🗁 Creating a Basic Schema with Zod

Import `z` and define a schema.

```javascript
import { z } from "zod";

export const userSchema = z.object({
  name: z.string(),
  email: z.email(),
  age: z.number(),
});
```

This schema describes an object containing three properties.

Example valid data:

```javascript
const user = {
  name: "Muhammad",
  email: "muhammad@example.com",
  age: 25,
};

const result = userSchema.safeParse(user);

console.log(result.success);
// true
```

Example invalid data:

```javascript
const user = {
  name: "Muhammad",
  email: "invalid-email",
  age: "25",
};

const result = userSchema.safeParse(user);

console.log(result.success);
// false
```

The schema rejects the invalid email and the string value supplied for `age`.

# 🗁 Adding Validation Constraints

Schemas can define additional constraints.

```javascript
import { z } from "zod";

export const userSchema = z.object({
  name: z.string().min(2).max(100),

  email: z.email(),

  age: z.number().int().min(18).max(120),

  password: z.string().min(12).max(128),
});
```

The schema enforces:

* Name length between 2 and 100 characters.
* Valid email format.
* Integer age between 18 and 120.
* Password length between 12 and 128 characters.

These are example application policies. Actual constraints should reflect the product's requirements.

# 🗁 Required and Optional Fields in Zod

Zod object properties are required by default.

```javascript
const userSchema = z.object({
  name: z.string(),
  email: z.email(),
});
```

Both properties must exist.

Use `.optional()` when a property may be omitted:

```javascript
const userSchema = z.object({
  name: z.string(),
  email: z.email(),
  phone: z.string().optional(),
});
```

Use `.nullable()` when a property may contain `null`:

```javascript
const userSchema = z.object({
  name: z.string(),
  phone: z.string().nullable(),
});
```

Combine them when the property may be missing or `null`:

```javascript
const userSchema = z.object({
  name: z.string(),
  phone: z.string().nullable().optional(),
});
```

# 🗁 Nested Object Validation

Schemas can validate nested objects.

```javascript
import { z } from "zod";

const addressSchema = z.object({
  street: z.string().min(1),
  city: z.string().min(1),
  country: z.string().min(1),
});

const userSchema = z.object({
  name: z.string().min(2),
  email: z.email(),
  address: addressSchema,
});
```

Example valid payload:

```json
{
  "name": "Muhammad",
  "email": "muhammad@example.com",
  "address": {
    "street": "Example Road",
    "city": "Dhaka",
    "country": "Bangladesh"
  }
}
```

If the nested `address` object does not satisfy its schema, the entire validation fails.

Nested schemas are useful for:

* User profiles.
* Shipping addresses.
* Billing information.
* Product specifications.
* Order details.
* Configuration objects.

# 🗁 Array Validation

Use `z.array()` to validate arrays.

```javascript
const tagsSchema = z.array(
  z.string().min(1)
);
```

This accepts an array of non-empty strings.

Add array constraints:

```javascript
const tagsSchema = z
  .array(z.string().min(1))
  .min(1)
  .max(10);
```

Example:

```javascript
const result = tagsSchema.safeParse([
  "javascript",
  "nodejs",
  "backend",
]);

console.log(result.success);
// true
```

An array containing a number or an empty string fails validation.

For arrays of objects:

```javascript
const productSchema = z.object({
  id: z.number().int().positive(),
  name: z.string().min(1),
});

const productsSchema = z.array(productSchema);
```

# 🗁 Enum Validation

Enums restrict a property to predefined values.

```javascript
const orderSchema = z.object({
  status: z.enum([
    "pending",
    "processing",
    "completed",
    "cancelled",
  ]),
});
```

Valid:

```javascript
{
  status: "processing"
}
```

Invalid:

```javascript
{
  status: "unknown"
}
```

Enum validation is useful for:

* Order statuses.
* User roles.
* Payment states.
* Account types.
* Notification categories.
* Application configuration.

# 🗁 Strict Object Validation

A schema should define how unexpected properties are handled.

Consider:

```javascript
const userSchema = z.object({
  name: z.string(),
  email: z.email(),
});
```

Incoming data:

```json
{
  "name": "Muhammad",
  "email": "muhammad@example.com",
  "role": "admin"
}
```

Zod's ordinary object schema strips unknown keys from the parsed result by default.

To reject unknown keys, use strict object validation:

```javascript
const userSchema = z.strictObject({
  name: z.string(),
  email: z.email(),
});
```

Now the unexpected `role` property causes validation to fail.

This is especially important for sensitive endpoints such as:

* User registration.
* Profile updates.
* Account permissions.
* Payment operations.
* Administrative operations.

Explicitly defining allowed properties helps prevent mass-assignment vulnerabilities.

# 🗁 Parsing and Validation

Zod provides two commonly used methods:

* `parse()`
* `safeParse()`

**Using parse()**

```javascript
const user = userSchema.parse({
  name: "Muhammad",
  email: "muhammad@example.com",
});
```

If validation succeeds, `parse()` returns the parsed data.

If validation fails, it throws a `ZodError`.

This is useful when the application already has a suitable exception-handling mechanism.

**Using safeParse()**

```javascript
const result = userSchema.safeParse({
  name: "Muhammad",
  email: "invalid",
});

if (!result.success) {
  console.log(result.error.issues);
} else {
  console.log(result.data);
}
```

`safeParse()` returns a result object instead of throwing for ordinary validation failures.

The result has two possible shapes:

```javascript
{
  success: true,
  data: {}
}
```

Or:

```javascript
{
  success: false,
  error: {}
}
```

For request validation middleware, `safeParse()` is often convenient because invalid user input is an expected outcome rather than an unexpected application exception.

# 🗁 Transforming Input During Parsing

Schemas can transform values when the API contract intentionally accepts a particular representation.

Example:

```javascript
const searchSchema = z.object({
  query: z.string().trim().min(1),
});
```

The parsed value contains the trimmed string.

For numeric query parameters, use an explicit conversion policy.

```javascript
const paginationSchema = z.object({
  page: z.string()
    .regex(/^[1-9]\d*$/)
    .transform(Number),

  limit: z.string()
    .regex(/^[1-9]\d*$/)
    .transform(Number)
    .pipe(z.number().int().max(100)),
});
```

This accepts positive integer strings and converts them into numbers.

Example:

```javascript
const result = paginationSchema.safeParse({
  page: "2",
  limit: "20",
});

if (result.success) {
  console.log(result.data);
}
```

Output:

```javascript
{
  page: 2,
  limit: 20
}
```

Strict conversion rules prevent surprising behavior from JavaScript's general-purpose `Number()` conversion.

# 🗁 Schema Inference with TypeScript

One of Zod's major advantages is its ability to infer TypeScript types from schemas.

```typescript
import { z } from "zod";

export const userSchema = z.object({
  name: z.string().min(2),
  email: z.email(),
  age: z.number().int().min(18),
});

export type User = z.infer<typeof userSchema>;
```

The inferred type is equivalent to:

```typescript
type User = {
  name: string;
  email: string;
  age: number;
};
```

The schema provides both runtime validation and compile-time type information.

For schemas that transform input values, distinguish between the input and output types:

```typescript
const schema = z.object({
  age: z.string()
    .regex(/^\d+$/)
    .transform(Number),
});

type Input = z.input<typeof schema>;

type Output = z.output<typeof schema>;
```

Conceptually:

```typescript
type Input = {
  age: string;
};

type Output = {
  age: number;
};
```

This distinction is useful when the incoming API representation differs from the application's internal representation.

# 🗁 Creating Reusable Schemas

Large applications often have similar validation requirements across multiple endpoints.

Instead of duplicating schemas, create reusable definitions.

Example:

```javascript
import { z } from "zod";

export const emailSchema = z.email();

export const passwordSchema = z
  .string()
  .min(12)
  .max(128);

export const usernameSchema = z
  .string()
  .trim()
  .min(3)
  .max(30);

export const userSchema = z.object({
  name: usernameSchema,
  email: emailSchema,
  password: passwordSchema,
});
```

This improves consistency and reduces duplicated validation logic.

Reusable schemas should represent stable domain concepts rather than forcing unrelated endpoints to share identical rules.

# 🗁 Schema Composition

Schemas can be combined or extended to represent related data structures.

For example:

```javascript
const baseUserSchema = z.object({
  name: z.string().min(2),
  email: z.email(),
});

const registrationSchema = baseUserSchema.extend({
  password: z.string().min(12),
});

const profileSchema = baseUserSchema.extend({
  bio: z.string().max(500).optional(),
});
```

This creates different schemas from a shared base.

Schema composition is useful when multiple endpoints operate on related entities but accept different fields.

For example:

* Registration requires a password.
* Profile updates may allow an optional biography.
* Administrative updates may include additional authorized fields.

Do not automatically reuse one schema for every operation. Each endpoint should enforce its own contract and authorization rules.

# 🗁 Express Validation Middleware

A reusable middleware can accept a schema and validate request data before the route handler executes.

Create:

`src/middleware/validate.js`

```javascript
export function validateBody(schema) {
  return (req, res, next) => {
    const result = schema.safeParse(req.body);

    if (!result.success) {
      return res.status(400).json({
        message: "Validation failed",
        errors: result.error.issues.map((issue) => ({
          field: issue.path.join("."),
          message: issue.message,
          code: issue.code,
        })),
      });
    }

    req.validatedBody = result.data;

    next();
  };
}
```

Create:

`src/schemas/user.schema.js`

```javascript
import { z } from "zod";

export const createUserSchema = z.strictObject({
  name: z.string().trim().min(2).max(100),

  email: z.email(),

  age: z.number().int().min(18).max(120),
});
```

Create:

`src/routes/user.routes.js`

```javascript
import express from "express";

import { createUserSchema } from "../schemas/user.schema.js";
import { validateBody } from "../middleware/validate.js";

const router = express.Router();

router.post(
  "/",
  validateBody(createUserSchema),
  async (req, res) => {
    const userData = req.validatedBody;

    res.status(201).json({
      message: "User data is valid",
      data: userData,
    });
  }
);

export default router;
```

The route receives normalized, validated data rather than relying directly on the original request body.

The application should use the validated result for subsequent processing.

# 🗁 Validating Route Parameters

Route parameters have their own validation requirements.

For example:

```text
GET /api/users/123
```

A parameter schema:

```javascript
import { z } from "zod";

export const userIdSchema = z.strictObject({
  id: z.string().regex(/^[1-9]\d*$/),
});
```

Reusable parameter middleware:

```javascript
export function validateParams(schema) {
  return (req, res, next) => {
    const result = schema.safeParse(req.params);

    if (!result.success) {
      return res.status(400).json({
        message: "Invalid route parameters",
        errors: result.error.issues,
      });
    }

    req.validatedParams = result.data;

    next();
  };
}
```

Use it:

```javascript
router.get(
  "/:id",
  validateParams(userIdSchema),
  async (req, res) => {
    const { id } = req.validatedParams;

    res.json({
      userId: id,
    });
  }
);
```

If the application uses UUIDs, database-specific identifiers, or another format, define the appropriate schema instead of assuming all identifiers are numeric.

# 🗁 Validating Query Parameters

Query parameters arrive as strings in typical Express requests.

Example:

```text
GET /api/products?page=2&limit=20
```

Create a query schema:

```javascript
import { z } from "zod";

export const productQuerySchema = z.strictObject({
  page: z.string()
    .regex(/^[1-9]\d*$/)
    .transform(Number),

  limit: z.string()
    .regex(/^[1-9]\d*$/)
    .transform(Number)
    .pipe(z.number().int().max(100)),
});
```

Create middleware:

```javascript
export function validateQuery(schema) {
  return (req, res, next) => {
    const result = schema.safeParse(req.query);

    if (!result.success) {
      return res.status(400).json({
        message: "Invalid query parameters",
        errors: result.error.issues,
      });
    }

    req.validatedQuery = result.data;

    next();
  };
}
```

Use it:

```javascript
router.get(
  "/",
  validateQuery(productQuerySchema),
  async (req, res) => {
    const { page, limit } = req.validatedQuery;

    res.json({
      page,
      limit,
    });
  }
);
```

This approach separates query parsing and validation from the route's business logic.

# 🗁 Validating Multiple Request Components

A single endpoint may need to validate:

* Request body.
* Route parameters.
* Query parameters.

A reusable middleware can validate all three.

```javascript
export function validateRequest(schemas) {
  return (req, res, next) => {
    const validated = {};

    const sources = {
      body: req.body,
      params: req.params,
      query: req.query,
    };

    const errors = [];

    for (const [key, schema] of Object.entries(schemas)) {
      const result = schema.safeParse(sources[key]);

      if (!result.success) {
        errors.push(
          ...result.error.issues.map((issue) => ({
            source: key,
            field: issue.path.join("."),
            message: issue.message,
          }))
        );
      } else {
        validated[key] = result.data;
      }
    }

    if (errors.length > 0) {
      return res.status(400).json({
        message: "Request validation failed",
        errors,
      });
    }

    req.validated = validated;

    next();
  };
}
```

Usage:

```javascript
router.post(
  "/users/:id",
  validateRequest({
    body: updateUserSchema,
    params: userIdSchema,
    query: paginationSchema,
  }),
  async (req, res) => {
    const { id } = req.validated.params;
    const body = req.validated.body;

    res.json({
      id,
      updatedData: body,
    });
  }
);
```

This pattern keeps validation consistent across request components.

# 🗁 Validation and Business Logic

Schema validation and business validation are related but different.

**Schema validation**

Checks whether data has the expected structure and format.

Examples:

* Email has an acceptable format.
* Age is an integer.
* Password satisfies length requirements.
* Order items contain valid identifiers.
* Quantity is a positive integer.

**Business validation**

Checks whether an operation is permitted according to application rules and current system state.

Examples:

* Email address is not already registered.
* Product has sufficient inventory.
* User is allowed to update a particular account.
* Order belongs to the authenticated customer.
* Payment amount matches the order.
* Account is eligible for a requested operation.

For example, this schema can validate an order's structure:

```javascript
const orderSchema = z.object({
  productId: z.string().min(1),
  quantity: z.number().int().positive(),
});
```

But it cannot establish that the product exists or that sufficient inventory is available.

Those checks belong in the service or business logic layer.

A typical processing flow:

```text
HTTP Request
    |
    v
Schema Validation
    |
    v
Authentication
    |
    v
Authorization
    |
    v
Business Validation
    |
    v
Database Operation
    |
    v
HTTP Response
```

The exact ordering of authentication, request parsing, and validation depends on the application. Security-sensitive operations must always enforce authorization before performing protected actions.

# 🗁 Validation Error Handling

A schema validation failure is generally a client input error.

A common HTTP status code is `400 Bad Request`.

Some APIs use `422 Unprocessable Content` when the request syntax is valid but its content violates application validation rules.

Choose a consistent convention and document it.

Example response:

```json
{
  "message": "Validation failed",
  "errors": [
    {
      "field": "email",
      "message": "Invalid email address"
    },
    {
      "field": "age",
      "message": "Too small: expected number to be >=18"
    }
  ]
}
```

Validation errors should be useful without exposing internal implementation details or sensitive values.

For public APIs, consider using stable application-defined error codes rather than exposing library-specific messages directly.

# 🗁 Testing Schema Validation

Schema validation should be tested independently from HTTP routes.

Example:

```javascript
import { describe, it, expect } from "vitest";
import { userSchema } from "../src/schemas/user.schema.js";

describe("userSchema", () => {
  it("accepts valid user data", () => {
    const result = userSchema.safeParse({
      name: "Muhammad",
      email: "muhammad@example.com",
      age: 25,
    });

    expect(result.success).toBe(true);
  });

  it("rejects an invalid email", () => {
    const result = userSchema.safeParse({
      name: "Muhammad",
      email: "invalid",
      age: 25,
    });

    expect(result.success).toBe(false);
  });

  it("rejects an invalid age", () => {
    const result = userSchema.safeParse({
      name: "Muhammad",
      email: "muhammad@example.com",
      age: 15,
    });

    expect(result.success).toBe(false);
  });

  it("rejects unknown properties", () => {
    const result = userSchema.safeParse({
      name: "Muhammad",
      email: "muhammad@example.com",
      age: 25,
      role: "admin",
    });

    expect(result.success).toBe(false);
  });
});
```

Test scenarios should include:

* Valid input.
* Missing required properties.
* Optional properties.
* Nullable properties.
* Empty strings.
* Incorrect data types.
* Values outside allowed ranges.
* Invalid nested objects.
* Invalid array elements.
* Unknown properties.
* Unicode input.
* Boundary values.
* Unexpected query parameter formats.

Also test the Express middleware to ensure that invalid requests never reach route handlers or database operations.

# 🗁 Common Schema Validation Mistakes

* Assuming TypeScript types validate incoming JSON.
* Reusing one schema for unrelated operations.
* Confusing optional and nullable properties.
* Accepting unexpected properties unintentionally.
* Using automatic coercion without understanding its behavior.
* Validating only the request body.
* Ignoring route and query parameter validation.
* Returning raw internal validation errors without reviewing them.
* Treating schema validation as a replacement for authorization.
* Performing database operations inside schema definitions.
* Using unvalidated request objects in database operations.
* Forgetting to test schema edge cases.
* Allowing excessively large arrays or deeply nested objects.
* Assuming successful schema validation guarantees business validity.

# 🗁 Schema Validation Best Practices

* Define schemas at application boundaries.
* Keep schemas separate from controllers and route handlers.
* Reuse stable validation rules where appropriate.
* Use strict schemas for security-sensitive request objects.
* Distinguish missing, optional, and nullable values.
* Validate nested objects and array elements.
* Define explicit parsing and coercion rules.
* Use inferred TypeScript types when supported by the library.
* Validate body, query, and route parameters independently.
* Process the parsed output instead of the original untrusted input.
* Keep business rules in the appropriate service layer.
* Return consistent and useful validation errors.
* Avoid exposing sensitive data in error responses.
* Test valid, invalid, and boundary inputs.
* Keep API schemas aligned with API documentation.

# 🗁 Key Takeaways

* Schema validation checks incoming data against a predefined structure and constraints.
* Schemas centralize validation logic and reduce duplication.
* TypeScript types do not perform runtime validation.
* Zod, Joi, class-validator, Ajv, and Valibot are common validation options.
* Schemas can validate primitive values, arrays, nested objects, and complex structures.
* Required, optional, and nullable properties have different meanings.
* Strict schemas help reject unexpected properties.
* Parsing can validate and normalize incoming data.
* Reusable middleware keeps Express controllers clean.
* Schema validation checks data structure, while business validation checks application rules.
* Validated and parsed data should be used for subsequent processing.

# 🗁 Practical Exercises

* Install Zod in an Express application.
* Create a reusable user registration schema.
* Add string length and email format constraints.
* Add numeric range and integer constraints.
* Implement optional and nullable properties.
* Create a nested address schema.
* Validate arrays of product objects.
* Add enum validation for order statuses.
* Reject unknown properties using strict object validation.
* Create reusable schemas for usernames and passwords.
* Implement schema validation middleware.
* Validate request bodies, route parameters, and query parameters.
* Use schema transformations for pagination parameters.
* Infer TypeScript types from schemas.
* Separate schema validation from business validation.
* Write unit tests for valid and invalid payloads.
* Write integration tests to verify that invalid requests never reach business logic.

# 🗁 Further Reading

* [Zod Documentation](https://zod.dev/)
* [Joi Documentation](https://joi.dev/)
* [class-validator Documentation](https://github.com/typestack/class-validator)
* [Ajv JSON Schema Validator](https://ajv.js.org/)
* [Valibot Documentation](https://valibot.dev/)
* [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
* [OWASP — Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
