# Input Validation

Input validation is a fundamental application security practice that ensures data received from users, external services, files, APIs, and other untrusted sources conforms to expected rules before it is processed.

Applications should never assume that incoming data is safe simply because it comes from a browser, mobile application, trusted network, or another internal service.

Attackers can bypass client-side validation and send arbitrary HTTP requests directly to application endpoints.

Effective input validation reduces security vulnerabilities, prevents malformed data, protects business logic, and improves application reliability.

# 🗁 Learning Objectives

After completing this document, you should understand:

* What input validation is.
* Why server-side validation is essential.
* Validation versus sanitization.
* Syntactic and semantic validation.
* Allowlist and denylist validation.
* Data type, length, range, and format validation.
* Request validation in Node.js and Express.
* Schema validation with TypeScript.
* File upload validation.
* Database and API input validation.
* Common input validation vulnerabilities.
* Secure input validation best practices.

# 🗁 What Is Input Validation?

Input validation is the process of checking whether incoming data satisfies predefined requirements before an application accepts or processes it.

Examples:

* An email address must follow an accepted email format.
* An age must be a valid integer within an allowed range.
* A username must follow defined length and character rules.
* A pagination limit must not exceed a configured maximum.
* A file upload must satisfy permitted size and file-type restrictions.
* A database identifier must have the expected format.

Example:

```typescript
function validateAge(age: unknown): boolean {
  return (
    typeof age === "number" &&
    Number.isInteger(age) &&
    age >= 18 &&
    age <= 120
  );
}
```

The function rejects values that do not satisfy the expected type and range.

# 🗁 Why Input Validation Matters

Unvalidated input can introduce several security and reliability problems.

| Vulnerability | Description |
|---|---|
| SQL Injection | Untrusted input changes SQL query structure |
| XSS | Untrusted content is interpreted as executable browser code |
| Command Injection | Input influences operating-system commands |
| Path Traversal | Input accesses files outside permitted directories |
| SSRF | Input causes unauthorized server-side network requests |
| Mass Assignment | Unexpected properties modify protected application fields |
| Denial of Service | Excessive or malformed input consumes resources |
| Business Logic Abuse | Invalid values bypass application rules |

Input validation is an important defense, but it does not replace parameterized queries, output encoding, authorization, or other security controls.

# 🗁 Server-Side Validation

Client-side validation improves user experience but cannot enforce application security.

For example, browser validation can be bypassed by:

* Disabling JavaScript.
* Modifying browser requests.
* Using browser developer tools.
* Sending requests through command-line clients.
* Calling APIs directly.

Therefore, validate untrusted data on the server.

```mermaid id="q2jd7s"
flowchart TD
    A[User Input] --> B[Browser Validation]
    B --> C[HTTP Request]
    C --> D[Server Receives Input]
    D --> E[Server-Side Validation]
    E --> F{Valid?}
    F -->|Yes| G[Process Request]
    F -->|No| H[Reject Request]
```

Client-side validation is supplementary. Server-side validation is the security enforcement point.

# 🗁 Syntactic Validation

Syntactic validation checks whether data follows an expected structure or format.

Examples:

* Email format.
* Date format.
* UUID format.
* Phone number structure.
* Numeric representation.
* JSON structure.

Example:

```typescript
function isValidEmailFormat(email: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}
```

This checks a basic email structure, but it does not establish that the address exists or can receive messages.

For production applications, use an appropriate validation library and perform additional verification when necessary.

# 🗁 Semantic Validation

Semantic validation checks whether a value makes sense within the application's business rules.

Examples:

* A user must be at least 18 years old.
* An order quantity must be positive.
* A booking date must not be in the past.
* A transaction amount must not exceed permitted limits.
* A requested product must be available.
* A user must not transfer funds beyond their authorized balance.

Example:

```typescript
function validateOrderQuantity(quantity: number): boolean {
  return (
    Number.isInteger(quantity) &&
    quantity >= 1 &&
    quantity <= 100
  );
}
```

A value can be syntactically valid but semantically invalid.

For example, `-10` is a valid integer but may be an invalid order quantity.

# 🗁 Allowlist Validation

Allowlist validation accepts only explicitly permitted values, formats, or characters.

This is generally preferable to denylist validation.

Example:

```typescript
const allowedRoles = [
  "user",
  "editor",
  "admin"
] as const;

type Role = (typeof allowedRoles)[number];

function isValidRole(value: unknown): value is Role {
  return (
    typeof value === "string" &&
    allowedRoles.includes(value as Role)
  );
}
```

Only the explicitly defined roles are accepted.

Allowlisting is particularly useful for:

* User roles.
* Sorting fields.
* Status values.
* File extensions.
* API operation types.
* Configuration options.

# 🗁 Denylist Validation

Denylist validation rejects known unwanted values or patterns.

For example, an application may reject certain control characters or known prohibited file extensions.

However, denylisting is generally weaker because attackers can use alternative encodings, unexpected characters, or new attack patterns.

Example:

```typescript
function containsNullByte(value: string): boolean {
  return value.includes("\0");
}
```

This detects a specific unwanted character but does not establish that the remaining input is safe.

Use denylisting as a supplementary control, not as the primary validation strategy.

# 🗁 Input Validation Strategies

Different data types require different validation rules.

| Validation Type | Purpose | Example |
|---|---|---|
| Type validation | Verify data type | String, number, boolean |
| Length validation | Restrict input size | Username length |
| Range validation | Restrict numeric values | Age between 18 and 120 |
| Format validation | Verify structure | Email or UUID |
| Allowlist validation | Accept approved values | User roles |
| Semantic validation | Enforce business rules | Order quantity |
| Structural validation | Verify object shape | API request schema |
| File validation | Restrict uploaded content | File size and actual format |

# 🗁 Validate Data Types

Never trust incoming JSON values to have the expected types.

Example:

```typescript
function validateUserId(value: unknown): string {
  if (typeof value !== "string") {
    throw new Error("User ID must be a string");
  }

  if (!/^[0-9a-f-]{36}$/i.test(value)) {
    throw new Error("Invalid user ID format");
  }

  return value;
}
```

For UUID validation, prefer a standards-compliant UUID library or a well-tested validator instead of relying on an incomplete custom expression.

Using `unknown` instead of `any` encourages explicit validation before accessing values.

# 🗁 Validate Input Length

Unrestricted input length can cause excessive memory consumption, database problems, and application performance issues.

Example:

```typescript
function validateUsername(username: string): boolean {
  return (
    username.length >= 3 &&
    username.length <= 30
  );
}
```

Set reasonable maximum lengths for:

* Usernames.
* Email addresses.
* Search queries.
* Comments.
* API request bodies.
* Uploaded filenames.
* Headers and metadata.

Also configure request-body size limits at the application and infrastructure layers.

# 🗁 Validate Numeric Ranges

Numeric inputs should be validated for type, integer requirements, minimum values, and maximum values.

Example:

```typescript
function validatePaginationLimit(
  value: unknown
): number {
  if (
    typeof value !== "number" ||
    !Number.isInteger(value) ||
    value < 1 ||
    value > 100
  ) {
    throw new Error("Invalid pagination limit");
  }

  return value;
}
```

Do not rely on implicit type conversion.

For example, an empty string, `NaN`, or an unexpected decimal value may produce incorrect behavior if validation is incomplete.

# 🗁 Validate Query Parameters

HTTP query parameters are commonly used for filtering, searching, sorting, and pagination.

Example request:

```http
GET /api/users?page=1&limit=20&sort=name
```

A secure implementation should:

* Validate parameter types.
* Restrict pagination ranges.
* Allowlist sorting fields.
* Validate filter operators.
* Apply query complexity limits.
* Enforce authorization for sensitive filters.

Example:

```typescript
const allowedSortFields = [
  "name",
  "email",
  "createdAt"
] as const;

function validateSortField(
  value: unknown
): string {
  if (
    typeof value !== "string" ||
    !allowedSortFields.includes(
      value as (typeof allowedSortFields)[number]
    )
  ) {
    throw new Error("Invalid sort field");
  }

  return value;
}
```

Never insert arbitrary user-controlled column names directly into SQL queries.

SQL parameter placeholders generally represent values, not identifiers. Dynamic identifiers must be selected from an explicit allowlist.

# 🗁 Validate Request Bodies

An API request body should conform to a defined schema.

Example:

```json
{
  "name": "John",
  "email": "john@example.com",
  "age": 25
}
```

Expected validation rules:

* `name` must be a string.
* `email` must follow an accepted email format.
* `age` must be an integer within the allowed range.
* Unexpected properties should be rejected or explicitly handled.

Do not automatically trust arbitrary properties received from the client.

# 🗁 Schema Validation with Zod

Zod is a TypeScript-first schema-validation library commonly used in Node.js applications.

Official documentation:

<https://zod.dev/>

Install:

```bash
npm install zod
```

Define a schema:

```typescript
import { z } from "zod";

const createUserSchema = z.object({
  name: z.string().min(2).max(100),

  email: z.string().email(),

  age: z.number().int().min(18).max(120)
}).strict();

type CreateUserInput = z.infer<
  typeof createUserSchema
>;
```

Validate incoming data:

```typescript
const result = createUserSchema.safeParse(
  req.body
);

if (!result.success) {
  return res.status(400).json({
    error: "Invalid request data",
    details: result.error.issues.map(issue => ({
      field: issue.path.join("."),
      message: issue.message
    }))
  });
}

const userData: CreateUserInput = result.data;
```

The `.strict()` method rejects unexpected object properties.

This helps reduce risks associated with mass assignment and unintended input fields.

# 🗁 Express Validation Middleware

Validation middleware allows request validation to be reused across multiple routes.

Example:

```typescript
import { z } from "zod";
import type {
  Request,
  Response,
  NextFunction
} from "express";

function validateBody<T extends z.ZodType>(
  schema: T
) {
  return (
    req: Request,
    res: Response,
    next: NextFunction
  ) => {
    const result = schema.safeParse(req.body);

    if (!result.success) {
      return res.status(400).json({
        error: "Validation failed",
        details: result.error.issues
      });
    }

    req.body = result.data;
    next();
  };
}
```

Use it in a route:

```typescript
const createUserSchema = z.object({
  name: z.string().min(2).max(100),
  email: z.string().email()
}).strict();

app.post(
  "/api/users",
  validateBody(createUserSchema),
  async (req, res) => {
    const user = await userService.create(req.body);

    res.status(201).json(user);
  }
);
```

This is an illustrative pattern. In larger TypeScript applications, use typed request-validation abstractions to preserve validated request types across middleware boundaries.

# 🗁 Validate All HTTP Input Sources

An Express application receives untrusted input from several locations.

| Source | Example | Validation |
|---|---|---|
| Request body | `req.body` | Schema validation |
| Query parameters | `req.query` | Type and range validation |
| Route parameters | `req.params` | Identifier validation |
| Headers | `req.headers` | Format and policy validation |
| Cookies | `req.cookies` | Signature and format validation |
| Uploaded files | `req.file` | Size and content validation |

Validation should occur at each relevant trust boundary.

# 🗁 Validate File Uploads

File uploads require multiple validation controls.

Do not rely only on the filename or browser-provided MIME type.

Recommended controls:

* Allowlist permitted file types.
* Check actual file signatures where appropriate.
* Restrict file size.
* Generate server-side filenames.
* Reject path separators and unexpected names.
* Store files outside executable application directories.
* Scan files where appropriate.
* Apply access control to uploaded files.

Example:

```typescript
const allowedMimeTypes = new Set([
  "image/jpeg",
  "image/png",
  "application/pdf"
]);

function validateFileMetadata(file: {
  mimetype: string;
  size: number;
}): boolean {
  return (
    allowedMimeTypes.has(file.mimetype) &&
    file.size <= 5 * 1024 * 1024
  );
}
```

This example validates metadata only. A production upload pipeline should also inspect file content and enforce secure storage and processing rules.

# 🗁 Validate URLs

Applications that accept URLs may be vulnerable to server-side request forgery when those URLs are fetched by the server.

URL validation should consider:

* Allowed schemes.
* Allowed hostnames.
* Allowed ports.
* DNS resolution behavior.
* Private and internal IP ranges.
* Redirect destinations.
* DNS rebinding.
* Network access restrictions.

Example of a basic hostname allowlist:

```typescript
const allowedHosts = new Set([
  "api.example.com",
  "files.example.com"
]);

function validateExternalUrl(value: string): URL {
  const url = new URL(value);

  if (url.protocol !== "https:") {
    throw new Error("Only HTTPS URLs are allowed");
  }

  if (!allowedHosts.has(url.hostname)) {
    throw new Error("Host is not allowed");
  }

  return url;
}
```

For server-side fetching, hostname validation alone is insufficient. The application must also enforce safe DNS resolution, block prohibited IP ranges, revalidate redirect targets, and apply outbound network restrictions.

# 🗁 Validate JSON Structure

Incoming JSON should be validated for:

* Expected object structure.
* Required fields.
* Allowed properties.
* Data types.
* Nested object structure.
* Array length.
* Maximum request size.
* Allowed values.

Example:

```typescript
const orderSchema = z.object({
  customerId: z.string().uuid(),

  items: z.array(
    z.object({
      productId: z.string().uuid(),
      quantity: z.number().int().min(1).max(100)
    }).strict()
  ).min(1).max(50)
}).strict();
```

This validates the basic structure of an order request.

Additional business validation must verify product availability, pricing, customer permissions, and transaction rules.

# 🗁 Avoid Mass Assignment

Mass assignment occurs when an application directly maps user-controlled properties into internal data models.

Unsafe example:

```typescript
await userRepository.update(
  userId,
  req.body
);
```

An attacker might submit unexpected properties such as:

```json
{
  "name": "John",
  "role": "admin",
  "isVerified": true
}
```

A safer implementation explicitly selects permitted fields:

```typescript
const updateData = {
  name: req.body.name,
  email: req.body.email
};

await userRepository.update(
  userId,
  updateData
);
```

Use strict request schemas and enforce authorization separately for sensitive fields.

# 🗁 Input Validation and Sanitization

Validation and sanitization are related but different concepts.

| Concept | Purpose |
|---|---|
| Validation | Determines whether input satisfies requirements |
| Sanitization | Transforms input according to a defined safety requirement |
| Output encoding | Ensures data is represented safely in a particular output context |

Example:

A username containing prohibited characters may be rejected through validation.

A text value displayed in HTML should be encoded for the HTML context rather than assuming that input validation alone prevents XSS.

Do not modify user input unnecessarily. Unexpected transformations can change legitimate data or create inconsistent application behavior.

# 🗁 Common Input Validation Mistakes

| Mistake | Why It Is Dangerous | Better Practice |
|---|---|---|
| Client-side-only validation | Can be bypassed | Validate on the server |
| Denylist-only validation | Attack patterns can change | Prefer allowlists |
| Trusting MIME headers | Headers can be forged | Inspect file content |
| Implicit type conversion | Unexpected values may be accepted | Validate exact types |
| Missing size limits | Resource exhaustion | Apply request and field limits |
| Accepting unknown properties | Mass assignment risk | Use strict schemas |
| Regex-only URL validation | Complex URL parsing is mishandled | Use URL parsers and network controls |
| Incomplete semantic checks | Invalid business operations | Validate business rules |
| Validation after processing | Unsafe data may already affect systems | Validate before use |

# 🗁 Input Validation Testing

Input validation should be tested using both expected and unexpected values.

Example test cases:

| Test Case | Input | Expected Result |
|---|---|---|
| Valid email | `user@example.com` | Accept |
| Invalid email | `invalid-email` | Reject |
| Minimum age | `18` | Accept |
| Below minimum age | `17` | Reject |
| Negative quantity | `-5` | Reject |
| Excessive quantity | `10000` | Reject |
| Unknown role | `superuser` | Reject |
| Unexpected property | `isAdmin: true` | Reject |
| Oversized request | Exceeds configured limit | Reject |

Example using Vitest:

```typescript
import { describe, expect, it } from "vitest";

describe("validateOrderQuantity", () => {
  it("accepts a valid quantity", () => {
    expect(validateOrderQuantity(5)).toBe(true);
  });

  it("rejects negative quantities", () => {
    expect(validateOrderQuantity(-5)).toBe(false);
  });

  it("rejects decimal quantities", () => {
    expect(validateOrderQuantity(2.5)).toBe(false);
  });

  it("rejects excessive quantities", () => {
    expect(validateOrderQuantity(101)).toBe(false);
  });
});
```

Also test malformed JSON, unexpected encodings, boundary values, and authorization-related business rules.

# 🗁 Input Validation Best Practices

* Validate every untrusted input on the server.
* Use established schema-validation libraries.
* Prefer allowlist validation.
* Validate exact data types.
* Enforce length and range limits.
* Separate syntactic and semantic validation.
* Reject unexpected properties where appropriate.
* Validate query parameters and route identifiers.
* Inspect uploaded file content.
* Restrict request-body sizes.
* Use parameterized database queries.
* Apply output encoding independently.
* Validate URLs before server-side network requests.
* Test boundary conditions and malformed input.
* Return clear but non-sensitive validation errors.

# 🗁 Practical Input Validation Checklist

**Request validation**

* [ ] Validate request bodies.
* [ ] Validate query parameters.
* [ ] Validate route parameters.
* [ ] Validate relevant headers and cookies.
* [ ] Reject unexpected object properties.

**Data validation**

* [ ] Validate exact data types.
* [ ] Enforce maximum lengths.
* [ ] Enforce numeric ranges.
* [ ] Validate formats.
* [ ] Apply business-rule validation.
* [ ] Restrict allowed values.

**Security controls**

* [ ] Enforce server-side validation.
* [ ] Use allowlists where practical.
* [ ] Use parameterized database queries.
* [ ] Apply context-aware output encoding.
* [ ] Restrict file uploads.
* [ ] Apply URL and network restrictions.
* [ ] Enforce request-size limits.

**Testing**

* [ ] Test valid input.
* [ ] Test invalid input.
* [ ] Test boundary values.
* [ ] Test malformed requests.
* [ ] Test unexpected properties.
* [ ] Test security-sensitive business rules.

# 🗁 Summary

Input validation ensures that application data conforms to expected structural, type, format, range, and business requirements.

It is a fundamental security control for web applications, APIs, databases, file uploads, and backend services.

Server-side validation must always enforce security requirements because client-side validation can be bypassed.

Prefer allowlist validation, strict schemas, explicit type checks, sensible size limits, and semantic business-rule validation.

Input validation must work alongside parameterized database queries, output encoding, authorization, and other security controls to provide comprehensive application protection.

# 🗁 References

* [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
* [OWASP Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html)
* [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
* [OWASP Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
* [Zod Documentation](https://zod.dev/)
* [Express Documentation](https://expressjs.com/)
* [TypeScript Documentation](https://www.typescriptlang.org/docs/)
* [CWE-20: Improper Input Validation](https://cwe.mitre.org/data/definitions/20.html)
