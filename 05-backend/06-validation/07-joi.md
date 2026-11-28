# Joi

Joi is a JavaScript schema validation library used to validate, describe, and transform data at runtime.

It allows developers to define validation rules for objects, strings, numbers, arrays, dates, and other data types.

Joi is commonly used in:

* Node.js applications.
* Express APIs.
* REST API request validation.
* Query parameter validation.
* Configuration validation.
* Environment variable validation.
* Form and data validation.
* Complex business input validation.

Example:

```javascript
import Joi from "joi";

const userSchema = Joi.object({
  name: Joi.string().required(),
  email: Joi.string().email().required(),
  age: Joi.number().integer().min(18).required(),
});
```

Validate data:

```javascript
const user = {
  name: "Muhammad",
  email: "muhammad@example.com",
  age: 25,
};

const { error, value } = userSchema.validate(user);

if (error) {
  console.log(error.details);
} else {
  console.log("Valid user:", value);
}
```

Joi checks the submitted value against the schema and returns either validation details or the validated output.

# 🗁 Why Use Joi?

Applications receive data from external sources that cannot automatically be trusted.

For example, an API might receive:

```json
{
  "name": "Muhammad",
  "email": "invalid-email",
  "age": "twenty-five"
}
```

Without validation, invalid data may enter application services and cause unexpected behavior.

Joi helps enforce data contracts before processing requests.

Its main benefits include:

* Declarative schema definitions.
* Runtime validation.
* Reusable validation rules.
* Nested object validation.
* Detailed validation errors.
* Data conversion and normalization.
* Conditional validation.
* Cross-field validation.
* Custom validation rules.
* Support for complex validation requirements.

# 🗁 Installation

Install Joi:

```bash
npm install joi
```

For a JavaScript project using ES modules:

```javascript
import Joi from "joi";
```

For CommonJS:

```javascript
const Joi = require("joi");
```

Example project structure:

```text
backend/
├── src/
│   ├── schemas/
│   │   └── user.schema.js
│   ├── middleware/
│   │   └── validate.js
│   ├── controllers/
│   ├── routes/
│   └── app.js
├── package.json
└── .env
```

Joi works with JavaScript and can also be used in TypeScript projects.

# 🗁 Basic Schema Definition

A Joi schema describes the expected structure and validation rules of a value.

Example:

```javascript
import Joi from "joi";

const userSchema = Joi.object({
  name: Joi.string(),
  email: Joi.string().email(),
  age: Joi.number(),
});
```

The schema expects an object containing:

* `name`: string.
* `email`: valid email string.
* `age`: number.

Valid input:

```javascript
{
  name: "Muhammad",
  email: "muhammad@example.com",
  age: 25
}
```

Invalid input:

```javascript
{
  name: "Muhammad",
  email: "invalid",
  age: "twenty-five"
}
```

Joi validates the values according to their defined schemas.

# 🗁 Primitive Types

Joi provides schema methods for common JavaScript data types.

**String**

```javascript
const nameSchema = Joi.string();
```

**Number**

```javascript
const ageSchema = Joi.number();
```

**Boolean**

```javascript
const activeSchema = Joi.boolean();
```

**Date**

```javascript
const dateSchema = Joi.date();
```

**Array**

```javascript
const tagsSchema = Joi.array();
```

**Object**

```javascript
const userSchema = Joi.object();
```

**Binary**

```javascript
const fileSchema = Joi.binary();
```

**Alternatives**

```javascript
const valueSchema = Joi.alternatives();
```

Each schema can be combined with additional validation rules.

# 🗁 String Validation

Joi provides several methods for validating strings.

**Minimum length**

```javascript
const usernameSchema = Joi.string().min(3);
```

**Maximum length**

```javascript
const usernameSchema = Joi.string().max(30);
```

**Exact length**

```javascript
const codeSchema = Joi.string().length(6);
```

**Email**

```javascript
const emailSchema = Joi.string().email();
```

**URI**

```javascript
const websiteSchema = Joi.string().uri();
```

**Regular expression**

```javascript
const usernameSchema = Joi.string().pattern(
  /^[a-zA-Z0-9_]+$/
);
```

**Alphanumeric**

```javascript
const usernameSchema = Joi.string().alphanum();
```

**Trim whitespace**

```javascript
const nameSchema = Joi.string().trim();
```

**Lowercase**

```javascript
const emailSchema = Joi.string().lowercase();
```

**Uppercase**

```javascript
const codeSchema = Joi.string().uppercase();
```

**Allowed values**

```javascript
const roleSchema = Joi.string().valid(
  "user",
  "admin",
  "moderator"
);
```

Combine multiple rules:

```javascript
const usernameSchema = Joi.string()
  .trim()
  .min(3)
  .max(30)
  .pattern(/^[a-zA-Z0-9_]+$/)
  .required();
```

# 🗁 Number Validation

Joi provides several numeric validation methods.

**Integer**

```javascript
const ageSchema = Joi.number().integer();
```

**Minimum**

```javascript
const ageSchema = Joi.number().min(18);
```

**Maximum**

```javascript
const ageSchema = Joi.number().max(120);
```

**Positive**

```javascript
const quantitySchema = Joi.number().positive();
```

**Negative**

```javascript
const temperatureSchema = Joi.number().negative();
```

**Greater than**

```javascript
const amountSchema = Joi.number().greater(0);
```

**Less than**

```javascript
const amountSchema = Joi.number().less(1000);
```

**Precision**

```javascript
const priceSchema = Joi.number().precision(2);
```

Combine rules:

```javascript
const ageSchema = Joi.number()
  .integer()
  .min(18)
  .max(120)
  .required();
```

# 🗁 Boolean Validation

Use `Joi.boolean()` to validate boolean values.

```javascript
const activeSchema = Joi.boolean();
```

Valid values:

```javascript
true
false
```

Joi can also convert certain string representations when conversion is enabled.

For example:

```javascript
const schema = Joi.boolean();

const result = schema.validate("true");

console.log(result.value);
```

To disable conversion:

```javascript
const result = schema.validate("true", {
  convert: false,
});
```

Use explicit conversion settings when an API must accept only actual boolean values.

# 🗁 Required and Optional Properties

Joi properties are optional by default.

Example:

```javascript
const userSchema = Joi.object({
  name: Joi.string(),
  email: Joi.string().email(),
});
```

Both properties can be omitted.

Use `.required()` when a property must be present:

```javascript
const userSchema = Joi.object({
  name: Joi.string().required(),
  email: Joi.string().email().required(),
});
```

Use `.optional()` to explicitly declare optionality:

```javascript
const userSchema = Joi.object({
  name: Joi.string().required(),
  nickname: Joi.string().optional(),
});
```

Use `.forbidden()` when a property must not be supplied:

```javascript
const userSchema = Joi.object({
  name: Joi.string().required(),
  role: Joi.forbidden(),
});
```

This is useful when preventing clients from submitting server-controlled fields.

# 🗁 Nullable Values

Joi does not accept `null` for ordinary string and number schemas by default.

Use `.allow(null)` when null is permitted.

```javascript
const userSchema = Joi.object({
  name: Joi.string().required(),
  nickname: Joi.string().allow(null),
});
```

This accepts:

```javascript
{
  name: "Muhammad",
  nickname: null
}
```

Optionality and nullability are different:

* `.optional()` permits an omitted property.
* `.allow(null)` permits an explicit null value.
* Both can be combined.

```javascript
const userSchema = Joi.object({
  nickname: Joi.string().allow(null).optional(),
});
```

# 🗁 Object Validation

Use `Joi.object()` to validate object structures.

Example:

```javascript
const userSchema = Joi.object({
  id: Joi.number().integer().required(),
  name: Joi.string().required(),
  email: Joi.string().email().required(),
});
```

Nested objects are supported.

```javascript
const userSchema = Joi.object({
  name: Joi.string().required(),

  address: Joi.object({
    city: Joi.string().required(),
    country: Joi.string().required(),
  }).required(),
});
```

Valid data:

```javascript
{
  name: "Muhammad",
  address: {
    city: "Dhaka",
    country: "Bangladesh"
  }
}
```

Nested schemas help represent complex request structures.

# 🗁 Unknown Properties

Joi object validation can control whether unknown properties are accepted.

Example:

```javascript
const userSchema = Joi.object({
  name: Joi.string().required(),
});
```

By default, unknown keys are rejected unless the validation options or schema permit them.

To allow unknown properties:

```javascript
const userSchema = Joi.object({
  name: Joi.string().required(),
}).unknown(true);
```

To explicitly reject them:

```javascript
const userSchema = Joi.object({
  name: Joi.string().required(),
}).unknown(false);
```

At validation time, another option is:

```javascript
const result = userSchema.validate(input, {
  allowUnknown: false,
});
```

Choose the behavior deliberately.

For sensitive endpoints, rejecting unexpected properties can help prevent mass-assignment problems.

# 🗁 Array Validation

Use `Joi.array()` to validate collections.

Example:

```javascript
const namesSchema = Joi.array().items(
  Joi.string()
);
```

Valid:

```javascript
[
  "Muhammad",
  "Ahmed",
  "Iqbal"
]
```

Invalid:

```javascript
[
  "Muhammad",
  25,
  true
]
```

Apply array constraints:

```javascript
const tagsSchema = Joi.array()
  .items(Joi.string())
  .min(1)
  .max(10)
  .required();
```

Validate arrays of objects:

```javascript
const productSchema = Joi.object({
  id: Joi.number().integer().required(),
  name: Joi.string().required(),
});

const productsSchema = Joi.array()
  .items(productSchema);
```

# 🗁 Array Uniqueness

Use `.unique()` to prevent duplicate values.

```javascript
const tagsSchema = Joi.array()
  .items(Joi.string())
  .unique();
```

Example:

```javascript
const result = tagsSchema.validate([
  "javascript",
  "nodejs",
  "javascript",
]);
```

For arrays of objects, uniqueness can be based on a particular property:

```javascript
const productsSchema = Joi.array()
  .items(
    Joi.object({
      id: Joi.number().required(),
      name: Joi.string().required(),
    })
  )
  .unique("id");
```

This is useful for collections where each object must have a distinct identifier.

# 🗁 Enumerations and Allowed Values

Joi uses `.valid()` to restrict values.

Example:

```javascript
const roleSchema = Joi.string().valid(
  "user",
  "admin",
  "moderator"
);
```

A value outside the allowed set fails validation.

For account status:

```javascript
const statusSchema = Joi.string().valid(
  "active",
  "inactive",
  "suspended"
);
```

You can also use `.invalid()` to reject specific values:

```javascript
const usernameSchema = Joi.string()
  .invalid("admin", "root", "system");
```

Allowed and forbidden values are useful for enums and business input constraints.

# 🗁 Date Validation

Use `Joi.date()` to validate date values.

```javascript
const dateSchema = Joi.date();
```

Date validation can also enforce boundaries.

```javascript
const bookingSchema = Joi.object({
  bookingDate: Joi.date()
    .min("now")
    .required(),
});
```

For ISO date strings:

```javascript
const dateSchema = Joi.date().iso();
```

Joi may convert supported date strings into JavaScript `Date` objects when conversion is enabled.

If the API contract requires an exact textual date format, validate that format explicitly rather than relying on broad date parsing.

# 🗁 Schema Composition

Joi supports reusable schemas and schema composition.

**Append**

Add properties to an existing object schema.

```javascript
const userSchema = Joi.object({
  name: Joi.string().required(),
});

const adminSchema = userSchema.append({
  permissions: Joi.array()
    .items(Joi.string())
    .required(),
});
```

**Keys**

Add or replace object keys.

```javascript
const userSchema = Joi.object({
  name: Joi.string(),
});

const updatedSchema = userSchema.keys({
  email: Joi.string().email().required(),
});
```

**Fork**

Modify selected keys.

```javascript
const userSchema = Joi.object({
  name: Joi.string(),
  email: Joi.string().email(),
});

const requiredUserSchema = userSchema.fork(
  ["name", "email"],
  (schema) => schema.required()
);
```

**Concat**

Combine compatible schemas.

```javascript
const baseSchema = Joi.object({
  name: Joi.string().required(),
});

const extraSchema = Joi.object({
  email: Joi.string().email().required(),
});

const userSchema = baseSchema.concat(extraSchema);
```

Schema composition helps reduce duplicated validation rules.

# 🗁 Alternatives

Use `Joi.alternatives()` when a value can satisfy one of several schemas.

Example:

```javascript
const idSchema = Joi.alternatives().try(
  Joi.string().uuid(),
  Joi.number().integer().positive()
);
```

Valid:

```javascript
"550e8400-e29b-41d4-a716-446655440000"
```

```javascript
123
```

Another example:

```javascript
const paymentMethodSchema = Joi.alternatives().try(
  Joi.string().valid("cash"),
  Joi.object({
    cardNumber: Joi.string().required(),
    expiryDate: Joi.string().required(),
  })
);
```

Alternatives are useful when APIs support multiple input representations.

# 🗁 Conditional Validation

Joi supports conditional rules using `.when()`.

Example:

```javascript
const userSchema = Joi.object({
  accountType: Joi.string()
    .valid("personal", "business")
    .required(),

  companyName: Joi.string().when("accountType", {
    is: "business",
    then: Joi.required(),
    otherwise: Joi.forbidden(),
  }),
});
```

For a business account, `companyName` is required.

For a personal account, it is forbidden.

Conditional validation is useful for:

* Different account types.
* Payment methods.
* Registration workflows.
* Optional configuration sections.
* Different shipping methods.

# 🗁 Cross-Field Validation

Some validation rules depend on multiple properties.

Joi provides `.with()`, `.without()`, `.xor()`, `.or()`, and related object relationships.

**With**

Require another property when a specified property exists.

```javascript
const userSchema = Joi.object({
  username: Joi.string(),
  password: Joi.string(),
}).with("username", "password");
```

**Without**

Prevent two properties from appearing together.

```javascript
const userSchema = Joi.object({
  username: Joi.string(),
  guestToken: Joi.string(),
}).without("username", "guestToken");
```

**Xor**

Require exactly one of the specified properties.

```javascript
const loginSchema = Joi.object({
  email: Joi.string().email(),
  username: Joi.string(),
  password: Joi.string().required(),
}).xor("email", "username");
```

**Or**

Require at least one specified property.

```javascript
const contactSchema = Joi.object({
  email: Joi.string().email(),
  phone: Joi.string(),
}).or("email", "phone");
```

These rules are useful when request fields depend on one another.

# 🗁 Custom Validation

Use `.custom()` to implement application-specific validation logic.

Example:

```javascript
const usernameSchema = Joi.string()
  .min(3)
  .custom((value, helpers) => {
    if (value.toLowerCase() === "admin") {
      return helpers.error("string.reserved");
    }

    return value;
  });
```

Define a custom message:

```javascript
const usernameSchema = Joi.string()
  .custom((value, helpers) => {
    if (value.toLowerCase() === "admin") {
      return helpers.error("string.reserved");
    }

    return value;
  })
  .messages({
    "string.reserved": "This username is reserved",
  });
```

Custom validation is useful when built-in methods do not express the required rule.

Keep custom validators focused and avoid placing complex database operations inside them.

# 🗁 Custom Error Messages

Joi supports custom error messages.

Example:

```javascript
const userSchema = Joi.object({
  name: Joi.string()
    .min(2)
    .max(100)
    .required(),

  email: Joi.string()
    .email()
    .required(),
});
```

Define messages:

```javascript
const userSchema = Joi.object({
  name: Joi.string()
    .min(2)
    .required(),

  email: Joi.string()
    .email()
    .required(),
}).messages({
  "string.empty": "Name cannot be empty",
  "string.min": "Name must contain at least 2 characters",
  "string.email": "Enter a valid email address",
  "any.required": "This field is required",
});
```

You can also define messages for individual schemas.

```javascript
const emailSchema = Joi.string()
  .email()
  .messages({
    "string.email": "Enter a valid email address",
  });
```

Custom messages improve the usability of API validation responses.

# 🗁 Data Conversion and Normalization

Joi can convert certain input values during validation.

Example:

```javascript
const schema = Joi.object({
  age: Joi.number().required(),
});

const result = schema.validate({
  age: "25",
});

console.log(result.value);
```

With conversion enabled, the string `"25"` can become the number `25`.

Disable conversion when strict input types are required:

```javascript
const result = schema.validate(input, {
  convert: false,
});
```

Joi also supports normalization rules such as:

```javascript
const emailSchema = Joi.string()
  .trim()
  .lowercase()
  .email();
```

Always decide whether conversion is appropriate for the particular API field.

# 🗁 Validation Options

Joi provides options that control how validation behaves.

Example:

```javascript
const result = userSchema.validate(input, {
  abortEarly: false,
  allowUnknown: false,
  convert: true,
});
```

Important options:

| Option | Purpose |
| --- | --- |
| `abortEarly` | Stop after the first validation error |
| `allowUnknown` | Allow unknown object properties |
| `convert` | Enable or disable conversion |
| `stripUnknown` | Remove unknown properties |
| `presence` | Set default required or optional behavior |
| `errors.label` | Control how property labels appear in messages |

For example, collect multiple errors:

```javascript
const result = userSchema.validate(input, {
  abortEarly: false,
});
```

Remove unknown properties:

```javascript
const result = userSchema.validate(input, {
  stripUnknown: true,
});
```

Be deliberate about stripping data. Rejecting unexpected fields is often preferable for sensitive APIs because it makes client mistakes visible.

# 🗁 Validation Errors

Joi returns an error object when validation fails.

Example:

```javascript
const result = userSchema.validate({
  name: "",
  email: "invalid",
  age: -5,
});

if (result.error) {
  console.log(result.error.details);
}
```

Each entry in `error.details` contains useful information, including:

* `message`: Human-readable explanation.
* `path`: Property path.
* `type`: Validation error type.
* `context`: Additional validation metadata.

Example error mapping:

```javascript
const errors = result.error.details.map((detail) => ({
  field: detail.path.join("."),
  code: detail.type,
  message: detail.message,
}));
```

This creates a simpler structure for API responses.

Avoid exposing internal validation metadata unnecessarily. Map Joi error types to application-owned error codes when defining a stable public API.

# 🗁 Express Request Validation Middleware

Joi can be integrated into Express using reusable middleware.

Create:

`src/middleware/validate.js`

```javascript
export function validate(schema, property = "body") {
  return (req, res, next) => {
    const result = schema.validate(req[property], {
      abortEarly: false,
      allowUnknown: false,
      convert: true,
    });

    if (result.error) {
      const errors = result.error.details.map((detail) => ({
        field: detail.path.join("."),
        code: detail.type,
        message: detail.message,
      }));

      return res.status(400).json({
        message: "Request validation failed",
        code: "VALIDATION_ERROR",
        errors,
      });
    }

    res.locals.validated = {
      ...res.locals.validated,
      [property]: result.value,
    };

    next();
  };
}
```

Create a user schema:

`src/schemas/user.schema.js`

```javascript
import Joi from "joi";

export const createUserSchema = Joi.object({
  name: Joi.string()
    .trim()
    .min(2)
    .max(100)
    .required(),

  email: Joi.string()
    .trim()
    .email()
    .required(),

  age: Joi.number()
    .integer()
    .min(18)
    .max(120)
    .required(),
});
```

Use the middleware:

```javascript
import express from "express";

import { validate } from "./middleware/validate.js";
import { createUserSchema } from "./schemas/user.schema.js";

const app = express();

app.use(express.json());

app.post(
  "/api/users",
  validate(createUserSchema),
  (req, res) => {
    const userData = res.locals.validated.body;

    res.status(201).json({
      message: "User created",
      data: userData,
    });
  }
);
```

This approach provides:

* Centralized validation.
* Reusable schemas.
* Consistent error formatting.
* Multiple validation errors.
* Access to normalized validated data.

The same middleware can validate query parameters or route parameters by changing the `property` argument.

# 🗁 Query Parameter Validation

HTTP query parameters are normally received as strings.

Example:

```text
GET /api/products?page=2&limit=20
```

Create a schema:

```javascript
const paginationSchema = Joi.object({
  page: Joi.number()
    .integer()
    .min(1)
    .default(1),

  limit: Joi.number()
    .integer()
    .min(1)
    .max(100)
    .default(20),
});
```

Validate:

```javascript
const result = paginationSchema.validate(req.query);

if (result.error) {
  return res.status(400).json({
    message: "Invalid pagination parameters",
  });
}

const { page, limit } = result.value;
```

Joi can convert compatible query strings into numbers when conversion is enabled.

# 🗁 Environment Variable Validation

Environment variables are external configuration input and should be validated before the application starts serving requests.

Example `.env`:

```env
PORT=3000
NODE_ENV=development
DATABASE_URL=postgresql://localhost:5432/app
```

Create a schema:

`src/config/env.js`

```javascript
import Joi from "joi";

const envSchema = Joi.object({
  PORT: Joi.number()
    .integer()
    .min(1)
    .max(65535)
    .default(3000),

  NODE_ENV: Joi.string()
    .valid("development", "test", "production")
    .default("development"),

  DATABASE_URL: Joi.string()
    .uri({
      scheme: ["postgres", "postgresql"],
    })
    .required(),
}).unknown(true);

const { error, value } = envSchema.validate(process.env, {
  abortEarly: false,
  convert: true,
});

if (error) {
  console.error("Invalid environment configuration:");
  console.error(error.details.map((detail) => detail.message));

  process.exit(1);
}

export const env = value;
```

Use the validated configuration:

```javascript
import { env } from "./config/env.js";

console.log(env.PORT);
console.log(env.NODE_ENV);
```

Allowing unknown properties here is intentional because `process.env` normally contains many unrelated environment variables.

Never print secret configuration values when validation fails.

# 🗁 Joi with TypeScript

Joi can be used in TypeScript applications.

Example:

```typescript
import Joi from "joi";

interface User {
  name: string;
  email: string;
  age: number;
}

const userSchema = Joi.object<User>({
  name: Joi.string().required(),
  email: Joi.string().email().required(),
  age: Joi.number().integer().required(),
});
```

Validate:

```typescript
const result = userSchema.validate(input);

if (result.error) {
  console.log(result.error.details);
} else {
  const user: User = result.value;
}
```

Unlike Zod, Joi does not provide the same schema-first TypeScript inference workflow. Teams commonly define TypeScript interfaces or types separately and use Joi schemas to enforce runtime constraints.

Keep the interface and schema synchronized through tests and careful code organization.

# 🗁 Joi with NestJS

NestJS provides official integration with `class-validator` and `class-transformer` through its validation pipeline.

Joi can also be used with NestJS through a custom pipe.

Example:

```typescript
import {
  ArgumentMetadata,
  BadRequestException,
  Injectable,
  PipeTransform,
} from "@nestjs/common";

import Joi from "joi";

@Injectable()
export class JoiValidationPipe implements PipeTransform {
  constructor(
    private readonly schema: Joi.ObjectSchema
  ) {}

  transform(value: unknown, metadata: ArgumentMetadata) {
    const result = this.schema.validate(value, {
      abortEarly: false,
      convert: true,
    });

    if (result.error) {
      throw new BadRequestException({
        message: "Validation failed",
        errors: result.error.details.map((detail) => ({
          field: detail.path.join("."),
          message: detail.message,
        })),
      });
    }

    return result.value;
  }
}
```

Use the pipe:

```typescript
@Post()
create(
  @Body(new JoiValidationPipe(createUserSchema))
  body: CreateUserDto
) {
  return this.usersService.create(body);
}
```

This example demonstrates the integration pattern. Define the schema and DTO types consistently, and prefer an application-owned validation error format.

# 🗁 Joi vs Zod

Both Joi and Zod provide runtime schema validation, but their design approaches differ.

| Feature | Joi | Zod |
| --- | --- | --- |
| Primary design | JavaScript schema validation | TypeScript-first schema validation |
| Runtime validation | Yes | Yes |
| Type inference | Limited compared with Zod | Built in |
| Schema definition | Fluent API | Fluent API |
| Custom validation | `.custom()` | `.refine()` and related APIs |
| Data conversion | Built-in conversion options | Explicit coercion and transformations |
| Conditional validation | `.when()` | Unions and refinements |
| Error details | `error.details` | `error.issues` |
| TypeScript integration | Separate types commonly used | Schema-derived types |
| Express integration | Middleware | Middleware |

Choose Joi when its mature JavaScript validation API and conversion options fit the project.

Choose Zod when schema-derived TypeScript types and a TypeScript-first development workflow are important.

Neither library automatically replaces authorization checks or business-rule enforcement.

# 🗁 Common Joi Mistakes

* Forgetting that properties are optional by default.
* Assuming Joi rejects unknown properties in every configuration.
* Enabling conversion without understanding its effects.
* Returning raw Joi error details directly to API clients.
* Using validation schemas to perform complex business operations.
* Repeating schemas instead of composing reusable definitions.
* Ignoring nested error paths.
* Failing to validate query parameters.
* Exposing sensitive configuration values in error logs.
* Maintaining TypeScript interfaces and Joi schemas without synchronization.
* Treating schema validation as authorization.
* Using `.stripUnknown()` without considering whether silently removing client input is appropriate.

# 🗁 Best Practices

* Define reusable schemas for important application data.
* Use `.required()` explicitly for mandatory fields.
* Use `.allow(null)` only when null is part of the API contract.
* Reject unknown properties on sensitive request schemas.
* Normalize input deliberately.
* Use `abortEarly: false` when clients benefit from receiving multiple errors.
* Validate request bodies, route parameters, and query parameters.
* Validate environment variables during application startup.
* Keep business rules in application services.
* Map Joi errors to stable application error codes.
* Avoid exposing internal validation metadata unnecessarily.
* Organize schemas by application domain.
* Test valid, invalid, and boundary values.
* Keep Joi schemas and TypeScript types synchronized.

# 🗁 Key Takeaways

* Joi is a JavaScript schema validation library.
* It validates external input at runtime.
* Schemas describe expected data types and constraints.
* Properties are optional by default.
* `.required()` makes a property mandatory.
* `.allow(null)` permits explicit null values.
* `.when()` supports conditional validation.
* `.custom()` supports application-specific validation.
* `.validate()` returns validated output and optional error information.
* Joi supports conversion and normalization.
* Express middleware can centralize request validation.
* Environment variables should be validated during startup.
* Joi and Zod solve similar problems but have different TypeScript integration approaches.

# 🗁 Practical Exercises

* Install Joi in a Node.js project.
* Create a user registration schema.
* Validate strings, numbers, and booleans.
* Practice required and optional properties.
* Validate nested objects.
* Reject unexpected properties.
* Validate arrays of objects.
* Enforce unique array values.
* Create enum-like validation rules.
* Practice conditional validation with `.when()`.
* Validate fields using `.xor()` and `.or()`.
* Write custom validation rules.
* Create reusable Express validation middleware.
* Validate request bodies, query parameters, and route parameters.
* Validate environment variables during startup.
* Convert Joi errors into a consistent API response.
* Write unit tests for successful and failed validation.

# 🗁 Further Reading

* [Joi Official Documentation](https://joi.dev/api/)
* [Joi GitHub Repository](https://github.com/hapijs/joi)
* [Joi API Reference](https://joi.dev/api/?v=18.0.1)
* [Express Documentation](https://expressjs.com/)
* [NestJS Validation](https://docs.nestjs.com/techniques/validation)
* [Zod Documentation](https://zod.dev/)
