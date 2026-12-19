# Validation Patterns

Validation patterns are reusable approaches for checking, transforming, and enforcing data constraints throughout an application.

Instead of implementing validation rules independently in every controller or service, applications use consistent patterns to validate data at appropriate boundaries.

Validation patterns help ensure that:

* Incoming data follows expected structures.
* Invalid data is rejected before business logic executes.
* Data transformations are predictable.
* Errors follow a consistent format.
* Business rules remain separate from input validation.
* Application services receive trustworthy, well-defined inputs.

Validation is an important part of backend architecture because external data must never be assumed to be valid.

# 🗁 Validation at Application Boundaries

An application boundary is a point where data enters or leaves a system.

Common boundaries include:

* HTTP request bodies.
* URL parameters.
* Query parameters.
* Environment variables.
* Database records.
* Message queue consumers.
* WebSocket messages.
* External API responses.
* File uploads.
* Internal service communication.

Each boundary should validate data according to its responsibilities.

Example:

```text
External Request
      |
      v
Request Parsing
      |
      v
Input Validation
      |
      v
Authentication
      |
      v
Authorization
      |
      v
Business Logic
      |
      v
Database Operations
      |
      v
Response Validation
      |
      v
HTTP Response
```

The exact order of middleware and application components depends on the framework, but validation should occur before untrusted values are used by business logic.

# 🗁 Schema-Based Validation

Schema-based validation describes the expected structure of data using a reusable schema.

Example using Zod:

```typescript
import { z } from "zod";

const createUserSchema = z.object({
  name: z.string().min(2).max(100),
  email: z.string().email(),
  age: z.number().int().min(18),
});

type CreateUserInput = z.infer<
  typeof createUserSchema
>;
```

Validate input:

```typescript
const result = createUserSchema.safeParse(input);

if (!result.success) {
  console.log(result.error.issues);
} else {
  const user = result.data;
}
```

Schema-based validation is useful because the expected data structure and its constraints are defined in one place.

Common schema validation libraries include:

* Zod.
* Joi.
* class-validator.
* Valibot.
* Yup.

Choose a library based on the project's language, type system, framework, and validation requirements.

# 🗁 DTO-Based Validation

A Data Transfer Object (DTO) defines the structure of data exchanged between application layers or across system boundaries.

DTO-based validation is common in NestJS applications.

Example:

```typescript
import {
  IsEmail,
  IsInt,
  IsString,
  Min,
} from "class-validator";

export class CreateUserDto {
  @IsString()
  name: string;

  @IsEmail()
  email: string;

  @IsInt()
  @Min(18)
  age: number;
}
```

A controller receives the validated DTO:

```typescript
@Post()
create(@Body() dto: CreateUserDto) {
  return this.usersService.create(dto);
}
```

DTOs help separate external request structures from database entities and internal domain models.

# 🗁 Validation Middleware Pattern

Validation middleware centralizes request validation before a controller executes.

Example:

```typescript
import { z } from "zod";

export function validateBody(schema: z.ZodType) {
  return (req, res, next) => {
    const result = schema.safeParse(req.body);

    if (!result.success) {
      return res.status(400).json({
        code: "VALIDATION_ERROR",
        errors: result.error.issues,
      });
    }

    res.locals.validatedBody = result.data;

    next();
  };
}
```

Use it in an Express route:

```typescript
app.post(
  "/users",
  validateBody(createUserSchema),
  (req, res) => {
    const input = res.locals.validatedBody;

    res.status(201).json({
      data: input,
    });
  }
);
```

Benefits:

* Controllers remain focused on HTTP handling.
* Validation logic is reusable.
* Error handling becomes consistent.
* Invalid requests are rejected early.

For production APIs, map schema issues into an application-owned error structure rather than exposing library-specific issue objects.

# 🗁 Centralized Validation Pattern

Centralized validation means defining common validation behavior in one reusable component.

Instead of repeating validation logic:

```typescript
app.post("/users", (req, res) => {
  // Validate user input.
});

app.post("/products", (req, res) => {
  // Repeat validation logic.
});

app.post("/orders", (req, res) => {
  // Repeat validation logic.
});
```

Create reusable middleware:

```typescript
function validate(schema, source = "body") {
  return (req, res, next) => {
    const result = schema.safeParse(req[source]);

    if (!result.success) {
      return next(
        new ValidationError(result.error.issues)
      );
    }

    res.locals.validated = {
      ...res.locals.validated,
      [source]: result.data,
    };

    next();
  };
}
```

Now different routes can reuse it:

```typescript
app.post(
  "/users",
  validate(createUserSchema),
  createUser
);

app.post(
  "/products",
  validate(createProductSchema),
  createProduct
);
```

Centralization reduces duplication and makes it easier to maintain consistent validation behavior.

# 🗁 Validate Different Request Sources

An HTTP request contains multiple sources of input.

Each source should be validated independently according to its purpose.

**Request body**

```typescript
app.post(
  "/users",
  validate(createUserSchema, "body"),
  createUser
);
```

**Query parameters**

```typescript
app.get(
  "/products",
  validate(paginationSchema, "query"),
  getProducts
);
```

**Route parameters**

```typescript
app.get(
  "/users/:id",
  validate(userIdSchema, "params"),
  getUser
);
```

A complete validation middleware should support the relevant request sources and preserve validated output for the controller.

Do not assume query parameters and route parameters have the same runtime types as JSON body properties. URL-derived values commonly arrive as strings.

# 🗁 Input Validation vs Sanitization

Validation and sanitization are related but different operations.

**Validation** checks whether input satisfies expected rules.

**Sanitization** transforms input into a safer or normalized representation.

Example validation:

```typescript
const usernameSchema = z.string()
  .min(3)
  .max(30);
```

Example normalization:

```typescript
const normalizedUsername = username.trim();
```

A combined schema:

```typescript
const usernameSchema = z.string()
  .trim()
  .min(3)
  .max(30)
  .regex(/^[a-zA-Z0-9_]+$/);
```

The schema trims whitespace and then validates the resulting value.

Important distinctions:

* Validation does not automatically make data safe for every output context.
* Sanitization does not replace validation.
* HTML escaping is context-dependent.
* SQL injection prevention should rely on parameterized queries.
* Shell commands require safe argument handling.
* URLs and file paths require domain-specific checks.

Do not blindly remove characters from user input. Such transformations can change legitimate data or create inconsistent application behavior.

# 🗁 Type Validation and Transformation

HTTP input frequently arrives in a different representation from the type expected by application logic.

For example:

```text
?page=2&limit=20
```

The values are strings even though pagination logic expects numbers.

A transformation schema can convert them:

```typescript
import { z } from "zod";

const paginationSchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(100).default(20),
});
```

Validate:

```typescript
const result = paginationSchema.safeParse(req.query);

if (result.success) {
  const { page, limit } = result.data;
}
```

Transformation should be explicit.

Be especially careful with boolean coercion. Some JavaScript conversion operations treat any non-empty string, including `"false"`, as truthy.

Define accepted representations deliberately.

# 🗁 Strict and Permissive Validation

Validation schemas can follow strict or permissive policies.

**Strict validation**

Rejects properties that are not defined in the schema.

Example with Zod:

```typescript
const userSchema = z.strictObject({
  name: z.string(),
  email: z.email(),
});
```

**Permissive validation**

Allows unknown properties according to the schema library's configured behavior.

Example:

```typescript
const userSchema = z.object({
  name: z.string(),
  email: z.email(),
});
```

The exact default behavior differs between validation libraries and versions.

Strict validation is useful when:

* Request fields are security-sensitive.
* Clients should follow an explicit contract.
* Unexpected fields could cause mass-assignment problems.
* API compatibility must be controlled.

Permissive validation can be useful when:

* Forward compatibility is important.
* Additional metadata is intentionally supported.
* A schema validates only part of a larger object.

Choose the policy deliberately rather than relying on library defaults.

# 🗁 Partial Update Validation

A common backend requirement is supporting partial resource updates.

For example, a user profile may contain:

```json
{
  "name": "Muhammad",
  "email": "muhammad@example.com",
  "age": 25
}
```

A PATCH request might update only one property:

```json
{
  "name": "Muhammad Iqbal"
}
```

A dedicated update schema can make properties optional.

Example using Zod:

```typescript
const createUserSchema = z.object({
  name: z.string().min(2),
  email: z.email(),
  age: z.number().int().min(18),
});

const updateUserSchema = createUserSchema.partial();
```

Now the update schema accepts any subset of the defined properties.

However, an empty object may also pass.

If at least one property must be supplied:

```typescript
const updateUserSchema = createUserSchema
  .partial()
  .refine(
    (data) => Object.keys(data).length > 0,
    {
      message: "At least one field must be provided",
    }
  );
```

Also consider the difference between an omitted field and a field explicitly set to `null`.

For example:

* Omitted `nickname`: leave unchanged.
* `nickname: null`: remove the nickname.
* `nickname: "Iqbal"`: update the nickname.

The application must define these semantics explicitly.

# 🗁 Validation vs Business Rules

Validation and business rules solve different problems.

**Input validation** checks whether supplied data has an acceptable structure and format.

**Business-rule validation** checks whether an operation is allowed according to application requirements.

Example input:

```json
{
  "quantity": 5,
  "productId": "product-123"
}
```

Input validation can verify:

* `quantity` is an integer.
* `quantity` is greater than zero.
* `productId` is a non-empty string.

Business logic must verify:

* The product exists.
* The product is active.
* Sufficient inventory is available.
* The customer is allowed to purchase it.
* The requested quantity is permitted.

Example service:

```typescript
async function createOrder(input: CreateOrderInput) {
  const product = await productRepository.findById(
    input.productId
  );

  if (!product) {
    throw new NotFoundError("Product not found");
  }

  if (product.status !== "active") {
    throw new ConflictError("Product is unavailable");
  }

  if (product.stock < input.quantity) {
    throw new ConflictError("Insufficient inventory");
  }

  return orderRepository.create({
    productId: product.id,
    quantity: input.quantity,
  });
}
```

The service enforces application rules using current system state.

A schema cannot reliably guarantee database-dependent conditions such as inventory availability because those conditions may change between validation and execution.

# 🗁 Validation and Database Constraints

Application validation improves usability, but database constraints provide an additional integrity boundary.

Consider a user table:

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    age INTEGER NOT NULL CHECK (age >= 18)
);
```

The database enforces:

* A unique email.
* A required email.
* A required age.
* A minimum age.

Application validation can detect obvious errors before database operations.

Database constraints protect integrity even when data enters through:

* Background workers.
* Administrative scripts.
* Other application services.
* Direct database operations.
* Concurrent requests.

Do not rely exclusively on application-level checks for invariants that the database can enforce.

# 🗁 Handling Race Conditions

A common mistake is checking uniqueness only in application code.

Example:

```typescript
const existingUser = await userRepository.findByEmail(
  input.email
);

if (existingUser) {
  throw new ConflictError("Email already exists");
}

await userRepository.create(input);
```

Two concurrent requests can both pass the check before either inserts a record.

This creates a race condition.

The correct approach is to enforce uniqueness in the database and handle the resulting unique-constraint violation.

```typescript
try {
  return await userRepository.create(input);
} catch (error) {
  if (isUniqueConstraintViolation(error)) {
    throw new ConflictError("Email already exists");
  }

  throw error;
}
```

Application-level pre-checks can still improve the user experience, but the database constraint is authoritative.

# 🗁 Validation Error Normalization

Different validation libraries produce different error structures.

For example:

* Zod returns issues.
* Joi returns error details.
* class-validator returns validation error objects.

A backend should avoid exposing library-specific error formats as its permanent public API.

Normalize them into a consistent application-owned structure.

Example:

```json
{
  "type": "https://api.example.com/problems/validation",
  "title": "Validation failed",
  "status": 400,
  "code": "VALIDATION_ERROR",
  "errors": [
    {
      "field": "email",
      "code": "INVALID_EMAIL",
      "message": "Enter a valid email address"
    },
    {
      "field": "age",
      "code": "MINIMUM_VALUE",
      "message": "Age must be at least 18"
    }
  ]
}
```

Benefits:

* Consistent API responses.
* Stable frontend integration.
* Easier localization.
* Freedom to replace validation libraries.
* Better automated testing.
* Centralized error handling.

Use stable application-owned error codes rather than making clients depend on library-specific messages.

# 🗁 Validation Error Middleware

Centralize validation error handling using application-specific error classes.

Example:

```typescript
export class ValidationError extends Error {
  constructor(
    public readonly errors: Array<{
      field: string;
      code: string;
      message: string;
    }>
  ) {
    super("Request validation failed");

    this.name = "ValidationError";
  }
}
```

A validation middleware can throw this error:

```typescript
function validateBody(schema) {
  return (req, res, next) => {
    const result = schema.safeParse(req.body);

    if (!result.success) {
      return next(
        new ValidationError(
          result.error.issues.map((issue) => ({
            field: issue.path.join("."),
            code: issue.code,
            message: issue.message,
          }))
        )
      );
    }

    res.locals.validatedBody = result.data;

    next();
  };
}
```

Centralized Express error middleware:

```typescript
app.use((error, req, res, next) => {
  if (error instanceof ValidationError) {
    return res.status(400).json({
      code: "VALIDATION_ERROR",
      message: "Request validation failed",
      errors: error.errors,
    });
  }

  next(error);
});
```

The final error handler should also handle unexpected errors without exposing stack traces or internal implementation details.

# 🗁 Response Validation

Validation is not limited to incoming data.

Applications should also ensure that outgoing data follows the expected response contract.

For example, a database record may contain internal properties:

```typescript
const user = {
  id: 1,
  name: "Muhammad",
  email: "muhammad@example.com",
  passwordHash: "internal-hash",
  resetToken: "internal-token",
};
```

Returning the entire object would expose sensitive information.

Define a response schema:

```typescript
const userResponseSchema = z.object({
  id: z.number(),
  name: z.string(),
  email: z.email(),
});
```

Construct a safe response:

```typescript
const response = {
  id: user.id,
  name: user.name,
  email: user.email,
};

const validatedResponse = userResponseSchema.parse(
  response
);
```

Response validation can detect:

* Missing response properties.
* Incorrect data types.
* Invalid serialization.
* Unexpected API contract changes.
* Accidental exposure of internal fields.

For sensitive responses, explicitly constructing the response object is an important security practice.

# 🗁 Validation of External API Responses

External services are another untrusted data source.

Even if an API provider documents its response structure, the actual response may change or contain unexpected values.

Example:

```typescript
const externalUserSchema = z.object({
  id: z.string(),
  name: z.string(),
  email: z.email(),
});
```

Fetch and validate:

```typescript
const response = await fetch(
  "https://api.example.com/users/123"
);

if (!response.ok) {
  throw new Error("External API request failed");
}

const payload = await response.json();

const user = externalUserSchema.parse(payload);
```

This creates a clear boundary between external data and internal application logic.

For production systems, also consider timeouts, retries, response-size limits, and handling of non-JSON responses.

# 🗁 Validation for Message Queues

Background workers consume messages that may have been produced by different services or application versions.

Validate message payloads before processing them.

Example:

```typescript
const orderMessageSchema = z.object({
  eventId: z.string().uuid(),
  eventType: z.literal("order.created"),
  orderId: z.string(),
  customerId: z.string(),
  total: z.number().positive(),
});
```

Validate a message:

```typescript
async function processOrderMessage(message: unknown) {
  const result = orderMessageSchema.safeParse(message);

  if (!result.success) {
    throw new InvalidMessageError(
      "Invalid order event payload"
    );
  }

  return orderService.process(result.data);
}
```

Message validation helps prevent malformed events from breaking workers.

For production message processing, distinguish permanent invalid messages from temporary processing failures.

Invalid messages may need to be rejected or routed to a dead-letter queue rather than retried indefinitely.

# 🗁 Validation for File Uploads

File uploads require validation beyond checking a filename extension.

Important properties include:

* File size.
* File type.
* MIME type.
* Actual file signature.
* File content.
* File dimensions where applicable.
* Upload permissions.
* Storage constraints.

Example Express middleware:

```typescript
const upload = multer({
  limits: {
    fileSize: 5 * 1024 * 1024,
    files: 1,
  },

  fileFilter(req, file, callback) {
    const allowedTypes = [
      "image/jpeg",
      "image/png",
    ];

    if (!allowedTypes.includes(file.mimetype)) {
      return callback(
        new Error("Unsupported file type")
      );
    }

    callback(null, true);
  },
});
```

The MIME type supplied by a client is not trustworthy by itself.

Inspect file signatures and validate actual content using appropriate file-processing libraries.

# 🗁 Validation and Security

Validation is part of a broader security strategy.

Important practices include:

* Treat all external input as untrusted.
* Reject unexpected fields where appropriate.
* Validate identifiers and resource ownership.
* Enforce request-size limits.
* Validate uploaded file content.
* Use parameterized database queries.
* Avoid unsafe shell command construction.
* Avoid exposing internal validation metadata.
* Prevent mass assignment.
* Enforce authorization independently.
* Validate data received from external services.
* Avoid trusting client-side validation.

A valid request is not necessarily an authorized request.

For example, a request containing a valid `userId` does not prove that the requester has permission to access that user's data.

# 🗁 Validation Performance

Validation has a runtime cost.

Most ordinary schema validation is inexpensive, but complex validation can become expensive when applied to large payloads or high-volume requests.

Consider:

* Maximum request body size.
* Maximum array length.
* Maximum string length.
* Nested object depth.
* Regular expression complexity.
* Expensive custom validators.
* Database queries inside validators.
* Repeated validation of unchanged data.

Avoid complex regular expressions that can cause catastrophic backtracking.

Avoid performing unnecessary database queries inside property-level validation decorators.

For high-throughput systems, benchmark expensive validation paths and enforce reasonable input limits.

# 🗁 Validation Testing Patterns

Validation rules should be tested independently from application business logic.

A good test suite covers:

**Valid input**

```typescript
const result = createUserSchema.safeParse({
  name: "Muhammad",
  email: "muhammad@example.com",
  age: 25,
});

expect(result.success).toBe(true);
```

**Invalid input**

```typescript
const result = createUserSchema.safeParse({
  name: "",
  email: "invalid",
  age: 15,
});

expect(result.success).toBe(false);
```

**Boundary values**

```typescript
expect(
  createUserSchema.safeParse({
    name: "Ab",
    email: "a@example.com",
    age: 18,
  }).success
).toBe(true);
```

**Unexpected properties**

```typescript
const result = strictUserSchema.safeParse({
  name: "Muhammad",
  email: "muhammad@example.com",
  isAdmin: true,
});

expect(result.success).toBe(false);
```

**Partial updates**

Test omitted fields, explicit null values, and empty update objects.

**Nested validation**

Test invalid nested properties and array elements.

**Error response contracts**

Verify status codes, field paths, error codes, and the absence of sensitive values.

# 🗁 Common Validation Architecture Mistakes

* Putting all validation rules inside controllers.
* Duplicating schemas across endpoints.
* Mixing input validation with business logic.
* Treating TypeScript types as runtime validation.
* Validating only request bodies while ignoring query parameters.
* Trusting client-side validation.
* Returning raw validation library errors.
* Using database lookups for every simple field constraint.
* Relying on application checks instead of database constraints.
* Performing expensive asynchronous operations during validation.
* Accepting unknown properties unintentionally.
* Confusing validation with authorization.
* Validating input but ignoring external service responses.
* Failing to validate background job payloads.
* Returning database entities directly as API responses.

# 🗁 Recommended Validation Architecture

A maintainable backend can organize validation responsibilities into dedicated layers.

```text
src/
├── modules/
│   └── users/
│       ├── dto/
│       │   ├── create-user.dto.ts
│       │   └── update-user.dto.ts
│       ├── schemas/
│       │   ├── create-user.schema.ts
│       │   └── update-user.schema.ts
│       ├── users.controller.ts
│       ├── users.service.ts
│       └── users.repository.ts
│
├── common/
│   ├── validation/
│   │   ├── validate.middleware.ts
│   │   ├── validation-error.ts
│   │   └── validation-error.formatter.ts
│   └── filters/
│       └── global-exception.filter.ts
│
└── app.ts
```

Responsibilities:

| Layer | Responsibility |
| --- | --- |
| DTO / Schema | Define expected input structure |
| Validation middleware / pipe | Execute validation |
| Error formatter | Normalize validation failures |
| Controller | Handle HTTP request and response |
| Service | Enforce business rules |
| Repository | Interact with persistence |
| Database | Enforce data integrity constraints |

Not every project needs both DTOs and separate schemas. Avoid maintaining duplicate representations without a clear reason.

# 🗁 Best Practices

* Validate all untrusted data at application boundaries.
* Use schemas or DTOs to define clear data contracts.
* Centralize reusable validation behavior.
* Keep validation separate from business logic.
* Distinguish missing, null, and empty values.
* Transform input explicitly.
* Reject unexpected properties when appropriate.
* Enforce database invariants with database constraints.
* Normalize errors into a stable application-owned format.
* Validate external API responses and queue messages.
* Validate outgoing responses for sensitive or contract-critical endpoints.
* Enforce file size and content restrictions.
* Test boundary values and invalid input.
* Keep custom validation rules focused.
* Monitor expensive validation operations.

# 🗁 Key Takeaways

* Validation patterns establish consistent data-quality boundaries.
* Middleware and framework pipes centralize request validation.
* DTOs and schemas describe expected data structures.
* Validation and sanitization are different operations.
* Transformation converts input into expected representations.
* Business rules must remain separate from structural validation.
* Database constraints protect data integrity against concurrency and alternate write paths.
* Validation errors should have a consistent public format.
* External API responses and background messages also require validation.
* Response validation helps protect API contracts and sensitive information.
* Validation is an important security layer, but it does not replace authentication or authorization.

# 🗁 Practical Exercises

* Build reusable request validation middleware.
* Validate request bodies, query parameters, and route parameters.
* Create strict and permissive schemas.
* Implement a partial update schema.
* Distinguish omitted fields from explicit null values.
* Normalize validation errors from Zod, Joi, and class-validator.
* Create a centralized validation error handler.
* Implement response validation for a user endpoint.
* Validate an external API response.
* Validate a background job payload.
* Add database constraints for unique and required fields.
* Handle a database uniqueness race condition.
* Validate uploaded file size and content.
* Write tests for boundary values and malformed input.
* Organize validation into reusable application modules.

# 🗁 Further Reading

* [Zod Documentation](https://zod.dev/)
* [Joi Documentation](https://joi.dev/api/)
* [class-validator Documentation](https://github.com/typestack/class-validator)
* [NestJS Validation](https://docs.nestjs.com/techniques/validation)
* [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
* [OWASP Mass Assignment Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html)
* [MDN HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP)
