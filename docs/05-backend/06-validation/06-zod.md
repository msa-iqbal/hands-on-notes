# Zod

Zod is a TypeScript-first schema validation library that allows developers to define data structures and validate values at runtime.

It is commonly used in:

* Node.js applications.
* Express APIs.
* NestJS applications.
* React applications.
* Form validation.
* API request validation.
* API response validation.
* Environment variable validation.
* Configuration validation.

Zod provides a declarative way to describe the expected structure of data.

Example:

```typescript
import { z } from "zod";

const userSchema = z.object({
  name: z.string(),
  email: z.email(),
  age: z.number(),
});
```

Validate data:

```typescript
const user = {
  name: "Muhammad",
  email: "muhammad@example.com",
  age: 25,
};

const result = userSchema.safeParse(user);

if (result.success) {
  console.log("Valid user:", result.data);
} else {
  console.log("Validation errors:", result.error.issues);
}
```

Zod checks the actual runtime values against the schema.

# 🗁 Why Use Zod?

TypeScript provides compile-time type checking, but TypeScript types do not exist at runtime.

Consider:

```typescript
interface User {
  name: string;
  age: number;
}

function createUser(user: User) {
  console.log(user);
}
```

TypeScript checks values during development and compilation.

However, external data can still contain unexpected values:

```typescript
const user = JSON.parse(
  '{"name":"Muhammad","age":"invalid"}'
);
```

The parsed value does not automatically become a valid `User`.

Zod solves this problem by validating actual runtime data.

Its main benefits include:

* Runtime validation.
* TypeScript type inference.
* Reusable schemas.
* Nested object validation.
* Data transformation.
* Detailed validation errors.
* Composable validation rules.
* Support for request and response validation.

# 🗁 Installation

Install Zod:

```bash
npm install zod
```

For TypeScript projects, install TypeScript and the relevant development tooling if they are not already configured:

```bash
npm install -D typescript tsx @types/node
```

Example project structure:

```text
backend/
├── src/
│   ├── schemas/
│   │   └── user.schema.ts
│   ├── controllers/
│   ├── routes/
│   └── app.ts
├── package.json
└── tsconfig.json
```

Zod works with both JavaScript and TypeScript.

TypeScript is particularly useful because Zod can infer static types directly from schemas.

# 🗁 Basic Schema Definition

A schema describes the expected structure of a value.

Example:

```typescript
import { z } from "zod";

const userSchema = z.object({
  name: z.string(),
  age: z.number(),
  active: z.boolean(),
});
```

The schema expects an object containing:

* `name`: string.
* `age`: number.
* `active`: boolean.

Valid data:

```typescript
const user = {
  name: "Muhammad",
  age: 25,
  active: true,
};
```

Invalid data:

```typescript
const user = {
  name: "Muhammad",
  age: "25",
  active: true,
};
```

The second object fails because `age` is a string rather than a number.

# 🗁 Primitive Types

Zod provides schemas for common JavaScript types.

**String**

```typescript
const nameSchema = z.string();
```

**Number**

```typescript
const ageSchema = z.number();
```

**Boolean**

```typescript
const activeSchema = z.boolean();
```

**BigInt**

```typescript
const amountSchema = z.bigint();
```

**Date**

```typescript
const dateSchema = z.date();
```

**Undefined**

```typescript
const undefinedSchema = z.undefined();
```

**Null**

```typescript
const nullSchema = z.null();
```

**Literal**

```typescript
const statusSchema = z.literal("active");
```

**Unknown**

```typescript
const valueSchema = z.unknown();
```

**Any**

```typescript
const anySchema = z.any();
```

Prefer `z.unknown()` over `z.any()` when the value has not yet been validated. It forces consumers to narrow or validate the value before using it safely.

# 🗁 String Validation

Zod provides several string validation methods.

**Minimum length**

```typescript
const usernameSchema = z.string().min(3);
```

**Maximum length**

```typescript
const usernameSchema = z.string().max(30);
```

**Exact length**

```typescript
const codeSchema = z.string().length(6);
```

**Email**

```typescript
const emailSchema = z.email();
```

**URL**

```typescript
const websiteSchema = z.url();
```

**UUID**

```typescript
const idSchema = z.uuid();
```

**Regular expression**

```typescript
const usernameSchema = z.string().regex(
  /^[a-zA-Z0-9_]+$/
);
```

**Prefix**

```typescript
const apiKeySchema = z.string().startsWith("sk_");
```

**Suffix**

```typescript
const filenameSchema = z.string().endsWith(".pdf");
```

**Trim whitespace**

```typescript
const nameSchema = z.string().trim();
```

Combine multiple rules:

```typescript
const usernameSchema = z.string()
  .trim()
  .min(3)
  .max(30)
  .regex(/^[a-zA-Z0-9_]+$/);
```

# 🗁 Number Validation

Zod provides numeric validation methods.

**Integer**

```typescript
const ageSchema = z.number().int();
```

**Minimum**

```typescript
const ageSchema = z.number().min(18);
```

**Maximum**

```typescript
const ageSchema = z.number().max(120);
```

**Positive**

```typescript
const quantitySchema = z.number().positive();
```

**Non-negative**

```typescript
const priceSchema = z.number().nonnegative();
```

**Non-zero**

```typescript
const amountSchema = z.number().nonzero();
```

**Finite**

```typescript
const scoreSchema = z.number().finite();
```

Combine rules:

```typescript
const ageSchema = z.number()
  .int()
  .min(18)
  .max(120);
```

Zod's ordinary number schema rejects `NaN` and infinities.

# 🗁 Boolean Validation

Boolean schemas validate actual boolean values.

```typescript
const activeSchema = z.boolean();
```

Valid:

```typescript
true
false
```

Invalid:

```typescript
"true"
"false"
1
0
```

When accepting string values from query parameters, define an explicit conversion strategy.

For example:

```typescript
const booleanQuerySchema = z
  .enum(["true", "false"])
  .transform((value) => value === "true");
```

This avoids JavaScript's common Boolean coercion problem:

```typescript
Boolean("false"); // true
```

# 🗁 Object Validation

Objects are among the most common structures validated by Zod.

Example:

```typescript
const userSchema = z.object({
  id: z.number(),
  name: z.string(),
  email: z.email(),
});
```

Validate:

```typescript
const result = userSchema.safeParse({
  id: 1,
  name: "Muhammad",
  email: "muhammad@example.com",
});
```

Nested objects are also supported.

```typescript
const userSchema = z.object({
  name: z.string(),

  address: z.object({
    city: z.string(),
    country: z.string(),
  }),
});
```

Example data:

```typescript
const user = {
  name: "Muhammad",
  address: {
    city: "Dhaka",
    country: "Bangladesh",
  },
};
```

# 🗁 Strict Objects and Unknown Properties

By default, `z.object()` strips unrecognized properties from parsed output.

Example:

```typescript
const userSchema = z.object({
  name: z.string(),
});

const result = userSchema.parse({
  name: "Muhammad",
  role: "admin",
});

console.log(result);
```

Parsed result:

```typescript
{
  name: "Muhammad"
}
```

If unknown properties should cause validation failure, use `z.strictObject()`.

```typescript
const userSchema = z.strictObject({
  name: z.string(),
});
```

Now this input fails:

```typescript
{
  name: "Muhammad",
  role: "admin"
}
```

For cases where unknown properties should be preserved, Zod also provides `z.looseObject()`.

```typescript
const userSchema = z.looseObject({
  name: z.string(),
});
```

Choose the appropriate behavior according to the API contract.

For sensitive operations such as account updates, strict schemas can help detect unexpected properties and reduce mass-assignment risks.

# 🗁 Optional Properties

Use `.optional()` when a property may be absent or have the value `undefined`.

```typescript
const userSchema = z.object({
  name: z.string(),
  nickname: z.string().optional(),
});
```

Both are valid:

```typescript
{
  name: "Muhammad"
}
```

```typescript
{
  name: "Muhammad",
  nickname: "Iqbal"
}
```

# 🗁 Nullable Properties

Use `.nullable()` when a property may contain `null`.

```typescript
const userSchema = z.object({
  name: z.string(),
  nickname: z.string().nullable(),
});
```

Valid:

```typescript
{
  name: "Muhammad",
  nickname: null
}
```

An optional nullable property can be defined as:

```typescript
const userSchema = z.object({
  nickname: z.string().nullable().optional(),
});
```

This accepts:

* A string.
* `null`.
* An omitted property.

Optional and nullable represent different data states and should not be treated as interchangeable.

# 🗁 Arrays

Use `z.array()` to validate collections.

```typescript
const namesSchema = z.array(z.string());
```

Valid:

```typescript
[
  "Muhammad",
  "Ahmed",
  "Iqbal"
]
```

Invalid:

```typescript
[
  "Muhammad",
  25,
  true
]
```

Apply array constraints:

```typescript
const tagsSchema = z.array(z.string())
  .min(1)
  .max(10);
```

Validate arrays of objects:

```typescript
const productSchema = z.object({
  id: z.number(),
  name: z.string(),
});

const productsSchema = z.array(productSchema);
```

# 🗁 Enumerations

Use `z.enum()` when a value must belong to a predefined set.

```typescript
const roleSchema = z.enum([
  "user",
  "admin",
  "moderator",
]);
```

Valid:

```typescript
"user"
"admin"
"moderator"
```

Invalid:

```typescript
"superadmin"
```

Enums are useful for:

* User roles.
* Account statuses.
* Order statuses.
* Payment methods.
* Supported sorting fields.
* Application categories.

For example:

```typescript
const orderSchema = z.object({
  status: z.enum([
    "pending",
    "processing",
    "shipped",
    "delivered",
    "cancelled",
  ]),
});
```

# 🗁 Literal Values

Use `z.literal()` when a value must equal a specific constant.

```typescript
const successSchema = z.literal("success");
```

Multiple literal values can be accepted using a union:

```typescript
const resultSchema = z.union([
  z.literal("success"),
  z.literal("failure"),
]);
```

Literals are useful for fixed configuration values and discriminated response structures.

# 🗁 Union Types

A union allows a value to satisfy one of several schemas.

```typescript
const idSchema = z.union([
  z.string(),
  z.number(),
]);
```

Valid:

```typescript
"123"
123
```

Another example:

```typescript
const paymentMethodSchema = z.union([
  z.literal("cash"),
  z.literal("card"),
  z.literal("bank"),
]);
```

For structured alternatives, use discriminated unions when possible.

# 🗁 Discriminated Unions

A discriminated union uses a shared property to identify which schema applies.

Example:

```typescript
const paymentSchema = z.discriminatedUnion("type", [
  z.object({
    type: z.literal("card"),
    cardNumber: z.string(),
    expiryDate: z.string(),
  }),

  z.object({
    type: z.literal("bank"),
    accountNumber: z.string(),
    bankName: z.string(),
  }),
]);
```

Card payment:

```typescript
{
  type: "card",
  cardNumber: "1234567890123456",
  expiryDate: "12/28"
}
```

Bank payment:

```typescript
{
  type: "bank",
  accountNumber: "123456789",
  bankName: "Example Bank"
}
```

Zod uses the `type` property to determine which schema should validate the object.

This is useful when API requests support multiple structured variants.

# 🗁 Record Schemas

Use `z.record()` to validate objects whose keys are dynamic.

Example:

```typescript
const scoresSchema = z.record(
  z.string(),
  z.number()
);
```

Valid:

```typescript
{
  mathematics: 90,
  physics: 85,
  programming: 95
}
```

Records are useful for:

* Dynamic configuration.
* Dictionaries.
* Metadata.
* Key-value collections.
* Language translations.

For fixed keys, prefer ordinary object schemas.

# 🗁 Tuple Schemas

A tuple validates an array with a fixed structure and position-specific types.

```typescript
const coordinatesSchema = z.tuple([
  z.number(),
  z.number(),
]);
```

Valid:

```typescript
[23.8103, 90.4125]
```

Invalid:

```typescript
["23.8103", 90.4125]
```

Tuples are useful when array positions have specific meanings.

# 🗁 Date Validation

Use `z.date()` when the input is already a JavaScript `Date` object.

```typescript
const dateSchema = z.date();
```

For ISO datetime strings:

```typescript
const dateTimeSchema = z.iso.datetime();
```

Example:

```typescript
const eventSchema = z.object({
  startsAt: z.iso.datetime(),
});
```

For date-only strings, define a separate format:

```typescript
const dateOnlySchema = z.iso.date();
```

A date string and a JavaScript `Date` object are different runtime types.

# 🗁 Schema Composition

Zod allows schemas to be combined and reused.

**Extend**

Add properties to an existing object schema.

```typescript
const userSchema = z.object({
  name: z.string(),
  email: z.email(),
});

const adminSchema = userSchema.extend({
  permissions: z.array(z.string()),
});
```

**Pick**

Select specific properties.

```typescript
const userNameSchema = userSchema.pick({
  name: true,
});
```

**Omit**

Exclude properties.

```typescript
const publicUserSchema = userSchema.omit({
  email: true,
});
```

**Partial**

Make all object properties optional.

```typescript
const updateUserSchema = userSchema.partial();
```

**Required**

Make optional object properties required.

```typescript
const requiredUserSchema = updateUserSchema.required();
```

These operations help avoid duplicating similar schemas.

For security-sensitive APIs, remember that `.partial()` only changes requiredness. It does not automatically define which fields a user is authorized to update.

# 🗁 Schema Merging

Two object schemas can be combined using `.extend()` or `.safeExtend()`.

Example:

```typescript
const profileSchema = z.object({
  name: z.string(),
});

const accountSchema = z.object({
  email: z.email(),
});

const userSchema = profileSchema.extend({
  email: accountSchema.shape.email,
});
```

Schema composition is useful for building larger structures from reusable pieces.

Use the appropriate composition method when extending schemas that contain refinements or other advanced behavior.

# 🗁 Parsing Data

Zod provides two primary parsing methods.

**parse()**

Validates data and returns parsed output.

```typescript
const user = userSchema.parse(input);
```

If validation fails, Zod throws a `ZodError`.

Use this when exceptions are appropriate for the surrounding error-handling strategy.

**safeParse()**

Validates data without throwing a validation exception.

```typescript
const result = userSchema.safeParse(input);

if (result.success) {
  console.log(result.data);
} else {
  console.log(result.error.issues);
}
```

The result is a discriminated union:

* `success: true` contains parsed data.
* `success: false` contains a validation error.

For request validation middleware, `safeParse()` is often convenient because invalid client input is an expected outcome.

# 🗁 Asynchronous Parsing

Some validation operations are asynchronous.

For example, an asynchronous refinement may check a value against an external source.

```typescript
const usernameSchema = z.string().refine(
  async (username) => {
    return username.length >= 3;
  },
  {
    error: "Username must contain at least 3 characters",
  }
);
```

Use asynchronous parsing:

```typescript
const result = await usernameSchema.safeParseAsync(
  "muhammad"
);
```

Or:

```typescript
const username = await usernameSchema.parseAsync(
  "muhammad"
);
```

A useful distinction: database uniqueness checks are usually better implemented in application services rather than embedded in basic input schemas. This keeps schema validation focused and allows business rules to be handled with proper transaction and concurrency controls.

# 🗁 Transformations

Zod can transform validated input into another representation.

Example:

```typescript
const nameSchema = z.string()
  .trim()
  .transform((value) => value.toUpperCase());
```

Input:

```typescript
"  Muhammad  "
```

Output:

```typescript
"MUHAMMAD"
```

Another example:

```typescript
const pageSchema = z.string()
  .regex(/^[1-9]\d*$/)
  .transform(Number);
```

Input:

```typescript
"5"
```

Output:

```typescript
5
```

Transformations are useful for normalizing data and converting HTTP string values into application types.

Be careful with automatic coercion when the API requires strict input formats.

# 🗁 Coercion

Zod provides coercion schemas for converting compatible input values.

**Number coercion**

```typescript
const numberSchema = z.coerce.number();
```

**Boolean coercion**

```typescript
const booleanSchema = z.coerce.boolean();
```

**String coercion**

```typescript
const stringSchema = z.coerce.string();
```

Coercion follows JavaScript conversion behavior.

For example:

```typescript
Boolean("false"); // true
Number("");       // 0
Number("0x10");   // 16
```

Therefore, coercion should be used only when those conversion rules match the API contract.

For a query parameter that must be exactly `"true"` or `"false"`, prefer an explicit schema:

```typescript
const booleanQuerySchema = z
  .enum(["true", "false"])
  .transform((value) => value === "true");
```

# 🗁 Refinements

Refinements allow developers to implement custom validation conditions.

Example:

```typescript
const passwordSchema = z.string()
  .min(12)
  .refine(
    (password) => /[A-Z]/.test(password),
    {
      error: "Password must contain an uppercase letter",
    }
  );
```

Another example:

```typescript
const ageSchema = z.number()
  .refine(
    (age) => age % 1 === 0,
    {
      error: "Age must be a whole number",
    }
  );
```

Refinements are useful when built-in validators cannot express a particular requirement.

# 🗁 Cross-Field Validation

Some validation rules depend on multiple properties.

For example, password confirmation requires two values to match.

```typescript
const registerSchema = z.object({
  password: z.string().min(12),
  confirmPassword: z.string(),
}).refine(
  (data) => data.password === data.confirmPassword,
  {
    path: ["confirmPassword"],
    error: "Passwords do not match",
  }
);
```

Another example is date ranges:

```typescript
const bookingSchema = z.object({
  startDate: z.iso.datetime(),
  endDate: z.iso.datetime(),
}).refine(
  (data) => new Date(data.endDate) > new Date(data.startDate),
  {
    path: ["endDate"],
    error: "End date must be after start date",
  }
);
```

Cross-field validation helps enforce relationships between properties.

For complex validation, use the appropriate refinement API and report issues against the relevant field.

# 🗁 Custom Error Messages

Zod supports custom messages for validation rules.

Example:

```typescript
const usernameSchema = z.string({
  error: "Username must be a string",
}).min(3, {
  error: "Username must contain at least 3 characters",
}).max(30, {
  error: "Username cannot exceed 30 characters",
});
```

For invalid formats:

```typescript
const emailSchema = z.email({
  error: "Enter a valid email address",
});
```

Custom messages make validation errors more understandable to API consumers.

# 🗁 Working with Validation Errors

Zod validation errors contain structured information.

Example:

```typescript
const result = userSchema.safeParse({
  name: "",
  email: "invalid",
});
```

Inspect the errors:

```typescript
if (!result.success) {
  console.log(result.error.issues);
}
```

An issue contains information such as:

* `code`: Validation issue type.
* `path`: Location of the invalid value.
* `message`: Human-readable explanation.

Example formatting:

```typescript
if (!result.success) {
  const errors = result.error.issues.map((issue) => ({
    field: issue.path.join("."),
    code: issue.code,
    message: issue.message,
  }));

  console.log(errors);
}
```

Zod also provides formatting helpers such as `z.treeifyError()` for representing nested validation errors.

For example:

```typescript
if (!result.success) {
  const formatted = z.treeifyError(result.error);

  console.log(formatted);
}
```

Choose the format that best fits your API's error contract.

# 🗁 Inferring TypeScript Types

One of Zod's most useful features is automatic TypeScript type inference.

Example:

```typescript
const userSchema = z.object({
  id: z.number(),
  name: z.string(),
  email: z.email(),
});
```

Infer the TypeScript type:

```typescript
type User = z.infer<typeof userSchema>;
```

Equivalent conceptual TypeScript type:

```typescript
type User = {
  id: number;
  name: string;
  email: string;
};
```

This prevents maintaining a separate schema and interface for the same data structure.

# 🗁 Input and Output Types

Transformations can make a schema's input and output types different.

Example:

```typescript
const ageSchema = z.string()
  .transform(Number);
```

Infer the types:

```typescript
type AgeInput = z.input<typeof ageSchema>;
type AgeOutput = z.output<typeof ageSchema>;
```

Conceptually:

```typescript
type AgeInput = string;
type AgeOutput = number;
```

Use:

* `z.input<typeof schema>` for the accepted input type.
* `z.output<typeof schema>` for the parsed output type.
* `z.infer<typeof schema>` as an alias for the output type.

This distinction is particularly important when transforming HTTP query parameters.

# 🗁 Request Validation with Express

Zod can validate incoming Express requests.

Create:

`src/schemas/user.schema.ts`

```typescript
import { z } from "zod";

export const createUserSchema = z.strictObject({
  name: z.string().trim().min(2).max(100),
  email: z.email(),
  age: z.number().int().min(18).max(120),
});

export type CreateUserInput = z.infer<
  typeof createUserSchema
>;
```

Create middleware:

`src/middleware/validate.ts`

```typescript
import type {
  Request,
  Response,
  NextFunction,
} from "express";

import type { ZodType } from "zod";

export function validateBody<T>(
  schema: ZodType<T>
) {
  return (
    req: Request,
    res: Response,
    next: NextFunction
  ) => {
    const result = schema.safeParse(req.body);

    if (!result.success) {
      return res.status(400).json({
        message: "Request validation failed",
        errors: result.error.issues.map((issue) => ({
          field: issue.path.join("."),
          code: issue.code,
          message: issue.message,
        })),
      });
    }

    res.locals.validatedBody = result.data;

    next();
  };
}
```

Use the middleware:

```typescript
import express from "express";

import {
  createUserSchema,
  type CreateUserInput,
} from "./schemas/user.schema.js";

import { validateBody } from "./middleware/validate.js";

const app = express();

app.use(express.json());

app.post(
  "/api/users",
  validateBody(createUserSchema),
  (req, res) => {
    const userData = res.locals.validatedBody as CreateUserInput;

    res.status(201).json({
      message: "User created",
      data: userData,
    });
  }
);
```

This example demonstrates the validation flow. In a larger TypeScript application, prefer a typed request context or a well-defined middleware abstraction instead of repeatedly asserting types for `res.locals`.

# 🗁 Query Parameter Validation

HTTP query parameters are usually strings.

Example:

```text
GET /api/products?page=2&limit=20
```

Create a schema:

```typescript
const paginationSchema = z.strictObject({
  page: z.string()
    .regex(/^[1-9]\d*$/)
    .transform(Number),

  limit: z.string()
    .regex(/^[1-9]\d*$/)
    .transform(Number)
    .pipe(z.number().int().max(100)),
});
```

Validate:

```typescript
const result = paginationSchema.safeParse(req.query);

if (!result.success) {
  return res.status(400).json({
    message: "Invalid query parameters",
  });
}

const { page, limit } = result.data;
```

The parsed result contains numeric values rather than the original query strings.

# 🗁 Environment Variable Validation

Environment variables are external configuration input and should be validated at application startup.

Example `.env`:

```env
PORT=3000
NODE_ENV=development
DATABASE_URL=postgresql://localhost:5432/app
```

Create a schema:

`src/config/env.ts`

```typescript
import { z } from "zod";

const envSchema = z.object({
  PORT: z.string()
    .regex(/^\d+$/)
    .transform(Number)
    .pipe(z.number().int().min(1).max(65535)),

  NODE_ENV: z.enum([
    "development",
    "test",
    "production",
  ]),

  DATABASE_URL: z.url(),
});

const result = envSchema.safeParse(process.env);

if (!result.success) {
  console.error("Invalid environment configuration");

  process.exit(1);
}

export const env = result.data;
```

Use the validated configuration:

```typescript
import { env } from "./config/env.js";

console.log(env.PORT);
console.log(env.NODE_ENV);
```

Failing early prevents the application from running with invalid configuration.

Do not print secret environment variable values when validation fails.

# 🗁 Response Validation with Zod

Zod can validate outgoing response data.

Create a schema:

```typescript
const userResponseSchema = z.strictObject({
  id: z.number().int(),
  name: z.string(),
  email: z.email(),
});
```

Map database data:

```typescript
function toUserResponse(user: {
  id: number;
  name: string;
  email: string;
  passwordHash: string;
}) {
  return {
    id: user.id,
    name: user.name,
    email: user.email,
  };
}
```

Validate before returning:

```typescript
const responseData = toUserResponse(user);

const result = userResponseSchema.safeParse(responseData);

if (!result.success) {
  throw new Error("Invalid API response");
}

res.json(result.data);
```

This ensures that the outgoing data satisfies the defined response schema.

# 🗁 Reusable Schema Organization

Keep schemas organized according to application domains and responsibilities.

Example:

```text
src/
├── schemas/
│   ├── user/
│   │   ├── user.schema.ts
│   │   ├── create-user.schema.ts
│   │   ├── update-user.schema.ts
│   │   └── user-response.schema.ts
│   ├── product/
│   │   ├── product.schema.ts
│   │   └── product-response.schema.ts
│   └── common/
│       ├── pagination.schema.ts
│       └── identifier.schema.ts
├── middleware/
│   └── validate.ts
├── controllers/
├── services/
└── app.ts
```

Good schema organization provides:

* Reusability.
* Separation of concerns.
* Easier maintenance.
* Clear API contracts.
* Better type inference.
* Consistent validation behavior.

Avoid placing every schema in one large file as the application grows.

# 🗁 Zod vs TypeScript Interfaces

Zod schemas and TypeScript interfaces serve different purposes.

| Feature | TypeScript interface | Zod schema |
| --- | --- | --- |
| Compile-time type checking | Yes | Through inferred types |
| Runtime validation | No | Yes |
| Type inference | TypeScript | Yes |
| Data transformation | No | Yes |
| Validation errors | No | Yes |
| External input validation | No | Yes |
| Schema composition | Type composition | Runtime schema composition |

A useful approach is to define the Zod schema once and infer the TypeScript type from it.

```typescript
const userSchema = z.object({
  name: z.string(),
  email: z.email(),
});

type User = z.infer<typeof userSchema>;
```

This keeps runtime validation and static typing aligned.

# 🗁 Zod vs Other Validation Libraries

Zod is one of several popular JavaScript validation libraries.

| Feature | Zod | Joi | class-validator |
| --- | --- | --- | --- |
| TypeScript support | Excellent | Good | Good |
| Runtime validation | Yes | Yes | Yes |
| Schema-based validation | Yes | Yes | Decorator-based |
| Type inference | Built in | Limited | TypeScript classes |
| Data transformation | Yes | Yes | Often used with class-transformer |
| NestJS integration | Manual or community integrations | Manual or community integrations | Officially supported integration |

Choose a library based on the application's architecture, team experience, and integration requirements.

# 🗁 Common Zod Mistakes

* Assuming TypeScript types replace runtime validation.
* Using `z.coerce.boolean()` without understanding JavaScript truthiness.
* Treating `.optional()` and `.nullable()` as identical.
* Using `z.any()` when `z.unknown()` is more appropriate.
* Forgetting to use parsed output from `safeParse()`.
* Returning raw database objects.
* Allowing unexpected properties in sensitive request schemas.
* Repeating similar schemas unnecessarily.
* Using asynchronous refinements without asynchronous parsing.
* Assuming schema validation enforces authorization.
* Performing complex business operations inside schema refinements.
* Exposing raw validation internals as a permanent API contract.
* Validating environment variables only after the application has started serving requests.

# 🗁 Best Practices

* Define reusable schemas for important application data.
* Use `z.infer()` to derive TypeScript types.
* Validate untrusted data at application boundaries.
* Prefer `safeParse()` when validation failures are expected.
* Use strict object schemas where unknown properties must be rejected.
* Use transformations for deliberate normalization.
* Avoid uncontrolled coercion.
* Separate schema validation from business logic.
* Validate environment variables during startup.
* Validate external service responses.
* Create explicit public response schemas.
* Keep schemas organized by domain.
* Use stable application-level error codes.
* Test valid, invalid, and boundary values.
* Keep the Zod version consistent with the APIs used in the project.

# 🗁 Key Takeaways

* Zod is a TypeScript-first runtime validation library.
* It validates actual JavaScript values rather than relying only on compile-time types.
* Schemas define the expected structure and constraints of data.
* `parse()` throws on failure, while `safeParse()` returns a result object.
* Zod supports strings, numbers, booleans, objects, arrays, unions, records, and more.
* Optional and nullable values represent different states.
* Transformations can convert input into normalized output.
* Refinements support custom validation rules.
* `z.infer()` derives TypeScript types from schemas.
* Zod can validate requests, responses, and environment configuration.
* Explicit response mapping helps prevent sensitive information exposure.

# 🗁 Practical Exercises

* Install Zod in a Node.js TypeScript project.
* Create a user schema.
* Validate strings, numbers, and booleans.
* Validate nested objects.
* Create array and enum schemas.
* Practice optional and nullable properties.
* Use strict objects to reject unknown properties.
* Build a registration schema.
* Create password confirmation validation.
* Build a pagination schema with transformations.
* Validate route parameters and query parameters.
* Create reusable Express validation middleware.
* Validate environment variables at startup.
* Create separate request and response schemas.
* Infer TypeScript types from schemas.
* Format validation errors into a consistent API response.
* Write unit tests for valid and invalid inputs.

# 🗁 Further Reading

* [Zod Official Documentation](https://zod.dev/)
* [Zod API Reference](https://zod.dev/api)
* [Zod Basics](https://zod.dev/basics)
* [Zod Error Customization](https://zod.dev/error-customization)
* [TypeScript Documentation](https://www.typescriptlang.org/docs/)
* [Express Documentation](https://expressjs.com/)
* [NestJS Validation](https://docs.nestjs.com/techniques/validation)
