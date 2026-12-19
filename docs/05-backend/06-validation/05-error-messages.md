# Validation Error Messages

Validation error messages explain why submitted data does not satisfy an application's validation rules.

When a client sends invalid data, the backend should return a clear, structured response describing the problem.

For example, consider this request:

```http
POST /api/users
Content-Type: application/json
```

```json
{
  "name": "",
  "email": "invalid-email",
  "age": -5
}
```

A validation response might look like this:

```json
{
  "message": "Request validation failed",
  "errors": [
    {
      "field": "name",
      "code": "too_small",
      "message": "Name must contain at least 2 characters"
    },
    {
      "field": "email",
      "code": "invalid_format",
      "message": "Enter a valid email address"
    },
    {
      "field": "age",
      "code": "too_small",
      "message": "Age must be at least 18"
    }
  ]
}
```

A good validation error response helps clients understand:

* Which field is invalid.
* What rule was violated.
* What kind of error occurred.
* How the submitted data should be corrected.

# 🗁 Why Error Messages Matter

Validation errors are part of the public API contract.

Poorly designed error messages create problems for both frontend developers and API consumers.

For example, consider:

```json
{
  "error": "Invalid input"
}
```

This response does not explain:

* Which field is invalid.
* Whether multiple fields failed.
* What value was expected.
* How the client should correct the request.

A better response provides field-level information:

```json
{
  "message": "Validation failed",
  "errors": [
    {
      "field": "email",
      "message": "Enter a valid email address"
    }
  ]
}
```

Good validation errors improve:

* Frontend form handling.
* Developer experience.
* API integration.
* Debugging.
* Automated testing.
* Consistency across endpoints.

# 🗁 Characteristics of Good Validation Messages

A useful validation message should be:

**Clear**

Explain the problem using understandable language.

```text
Invalid email address.
```

**Specific**

Identify the affected field and the violated rule.

```text
Password must contain at least 12 characters.
```

**Actionable**

Help the client understand how to fix the problem.

```text
Quantity must be between 1 and 100.
```

**Consistent**

Use predictable structures and terminology across endpoints.

**Safe**

Do not reveal sensitive values, internal implementation details, or database information.

**Stable**

Avoid making clients depend on exact human-readable message wording when a stable error code can serve that purpose.

# 🗁 Validation Error Structure

A well-designed API should use a consistent error structure.

Example:

```json
{
  "message": "Request validation failed",
  "code": "VALIDATION_ERROR",
  "errors": [
    {
      "field": "email",
      "code": "INVALID_FORMAT",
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

Common properties:

| Property | Purpose |
| --- | --- |
| `message` | General explanation |
| `code` | Stable error identifier |
| `errors` | Collection of validation errors |
| `field` | Field associated with the error |
| `code` inside error | Specific validation failure |
| `message` inside error | Human-readable explanation |

An API may also include a request identifier to help correlate errors with server logs.

Example:

```json
{
  "message": "Request validation failed",
  "code": "VALIDATION_ERROR",
  "requestId": "req-8f23a1",
  "errors": [
    {
      "field": "email",
      "code": "INVALID_FORMAT",
      "message": "Enter a valid email address"
    }
  ]
}
```

Avoid including the complete request body or sensitive field values in error responses.

# 🗁 Validation Error Codes

Error codes identify validation failures independently of their human-readable messages.

Examples:

| Error code | Meaning |
| --- | --- |
| `REQUIRED` | Required value is missing |
| `INVALID_TYPE` | Value has an unexpected type |
| `INVALID_FORMAT` | Value does not match the required format |
| `MINIMUM_LENGTH` | String is too short |
| `MAXIMUM_LENGTH` | String is too long |
| `MINIMUM_VALUE` | Number is below the allowed minimum |
| `MAXIMUM_VALUE` | Number exceeds the allowed maximum |
| `INVALID_ENUM` | Value is not an allowed option |
| `INVALID_DATE` | Date value is invalid |
| `UNKNOWN_FIELD` | Unexpected property was submitted |
| `INVALID_ARRAY` | Array structure is invalid |
| `DUPLICATE_VALUE` | Value violates a uniqueness rule |

Stable codes are particularly useful for frontend applications.

For example, the frontend can handle `INVALID_FORMAT` without depending on whether the message says:

```text
Enter a valid email address.
```

or:

```text
The email format is incorrect.
```

Human-readable wording can change without breaking client-side error handling.

# 🗁 Field Paths and Nested Errors

Validation errors should identify the exact location of an invalid value.

Consider this request:

```json
{
  "name": "Muhammad",
  "address": {
    "city": "",
    "postalCode": "invalid"
  }
}
```

A useful response:

```json
{
  "message": "Validation failed",
  "errors": [
    {
      "field": "address.city",
      "code": "MINIMUM_LENGTH",
      "message": "City is required"
    },
    {
      "field": "address.postalCode",
      "code": "INVALID_FORMAT",
      "message": "Enter a valid postal code"
    }
  ]
}
```

For arrays, include the element index when useful.

Example:

```json
{
  "items": [
    {
      "name": "Product A"
    },
    {
      "name": ""
    }
  ]
}
```

Error path:

```text
items.1.name
```

A consistent field-path convention makes it easier for frontend applications to associate errors with form controls.

# 🗁 Validation Error Messages with Zod

Zod provides structured validation issues that can be transformed into an API error format.

Install:

```bash
npm install zod
```

Define a schema:

```javascript
import { z } from "zod";

export const createUserSchema = z.strictObject({
  name: z.string()
    .trim()
    .min(2, {
      error: "Name must contain at least 2 characters",
    })
    .max(100, {
      error: "Name cannot exceed 100 characters",
    }),

  email: z.email({
    error: "Enter a valid email address",
  }),

  age: z.number()
    .int({
      error: "Age must be an integer",
    })
    .min(18, {
      error: "Age must be at least 18",
    }),
});
```

Validate the request:

```javascript
const result = createUserSchema.safeParse(req.body);

if (!result.success) {
  console.log(result.error.issues);
}
```

Zod returns structured issues containing information such as:

* Validation code.
* Field path.
* Error message.
* Validation-specific metadata.

A typical issue can be transformed into a simpler API representation:

```javascript
const errors = result.error.issues.map((issue) => ({
  field: issue.path.join("."),
  code: issue.code,
  message: issue.message,
}));
```

This separates the validation library's internal issue structure from the API's public error contract.

# 🗁 Centralized Validation Error Formatting

Instead of formatting validation errors separately in every route, create a reusable formatter.

File:

`src/utils/format-validation-errors.js`

```javascript
export function formatValidationErrors(issues) {
  return issues.map((issue) => ({
    field: issue.path.join("."),
    code: issue.code.toUpperCase(),
    message: issue.message,
  }));
}
```

Use it in a route:

```javascript
import { z } from "zod";
import { formatValidationErrors } from "../utils/format-validation-errors.js";

const createUserSchema = z.object({
  name: z.string().min(2),
  email: z.email(),
});

app.post("/api/users", (req, res) => {
  const result = createUserSchema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).json({
      message: "Request validation failed",
      code: "VALIDATION_ERROR",
      errors: formatValidationErrors(result.error.issues),
    });
  }

  res.status(201).json({
    message: "User created",
  });
});
```

This keeps error formatting consistent and makes future changes easier.

For production APIs, consider mapping library-specific issue codes to your own stable application error codes rather than exposing library implementation details directly.

# 🗁 Reusable Validation Middleware with Error Responses

A reusable middleware can validate request components and return standardized errors.

File:

`src/middleware/validate-request.js`

```javascript
import { formatValidationErrors } from "../utils/format-validation-errors.js";

export function validateRequest(schemas) {
  return (req, res, next) => {
    const sources = {
      body: req.body,
      params: req.params,
      query: req.query,
    };

    const validated = {};
    const errors = [];

    for (const [source, schema] of Object.entries(schemas)) {
      const result = schema.safeParse(sources[source]);

      if (!result.success) {
        errors.push(
          ...result.error.issues.map((issue) => ({
            source,
            ...formatValidationErrors([issue])[0],
          }))
        );
      } else {
        validated[source] = result.data;
      }
    }

    if (errors.length > 0) {
      return res.status(400).json({
        message: "Request validation failed",
        code: "VALIDATION_ERROR",
        errors,
      });
    }

    req.validated = validated;

    next();
  };
}
```

Use it:

```javascript
import { z } from "zod";
import { validateRequest } from "./middleware/validate-request.js";

const createUserSchema = z.strictObject({
  name: z.string().min(2),
  email: z.email(),
});

app.post(
  "/api/users",
  validateRequest({
    body: createUserSchema,
  }),
  (req, res) => {
    const userData = req.validated.body;

    res.status(201).json({
      message: "User created",
      data: userData,
    });
  }
);
```

The middleware provides:

* Centralized validation.
* Consistent error formatting.
* Field-level errors.
* Request-component identification.
* Validated data for controllers.

# 🗁 HTTP Status Codes for Validation Errors

Choose status codes according to the type of failure.

| Status | Usage |
| --- | --- |
| `400 Bad Request` | Malformed or invalid request |
| `413 Content Too Large` | Request exceeds configured size limits |
| `415 Unsupported Media Type` | Unsupported request representation |
| `422 Unprocessable Content` | Syntactically valid content violates application rules |

A common convention is to use `400` for all request validation failures.

Another convention uses `400` for malformed requests and `422` for semantically invalid content.

Both approaches can work when applied consistently and documented.

Do not use `500 Internal Server Error` for ordinary client validation failures.

A `500` response indicates an unexpected server-side failure.

# 🗁 Validation Errors vs Business Rule Errors

Not every rejected request is a validation error.

Consider an account registration request:

```json
{
  "name": "Muhammad",
  "email": "muhammad@example.com",
  "age": 25
}
```

The data may satisfy all schema constraints.

However, the email address may already belong to another account.

This is a business-rule conflict rather than a basic format validation failure.

Examples:

| Problem | Error category |
| --- | --- |
| Missing email | Input validation |
| Invalid email format | Input validation |
| Age below allowed minimum | Input validation |
| Email already registered | Business rule |
| Insufficient account balance | Business rule |
| Order cannot be cancelled after shipment | Business rule |
| User lacks permission | Authorization |
| Requested resource does not exist | Resource lookup |

A business-rule error might return:

```json
{
  "message": "Email address is already registered",
  "code": "EMAIL_ALREADY_EXISTS"
}
```

The application may use `409 Conflict` for uniqueness conflicts.

Separating these categories makes error handling easier to understand and maintain.

# 🗁 Error Message Localization

Applications serving users in multiple languages may need localized validation messages.

Instead of embedding translated strings directly in schemas, return stable error codes and translate them at the appropriate application boundary.

Example internal error:

```javascript
{
  field: "email",
  code: "INVALID_FORMAT",
}
```

The frontend can translate it:

```javascript
const messages = {
  INVALID_FORMAT: "Enter a valid email address",
  REQUIRED: "This field is required",
};
```

Another approach is server-side localization based on the user's language preference.

For example:

```http
Accept-Language: en
```

or:

```http
Accept-Language: bn
```

The backend can use a localization library to produce the appropriate message.

Important considerations:

* Keep error codes language-independent.
* Use consistent translations.
* Avoid translating internal identifiers.
* Define a fallback language.
* Do not let localization change validation behavior.

# 🗁 Security Considerations for Error Messages

Error messages can accidentally expose sensitive application information.

Avoid responses like:

```json
{
  "message": "Database query failed: duplicate key on users.email",
  "query": "INSERT INTO users ...",
  "stack": "..."
}
```

This reveals implementation details.

Prefer:

```json
{
  "message": "Unable to process the request",
  "code": "REQUEST_FAILED"
}
```

For validation failures, provide useful field-level information without exposing sensitive submitted values.

For example, do not return:

```json
{
  "field": "password",
  "submittedValue": "MySecretPassword123"
}
```

Other information that should generally remain internal includes:

* Database connection strings.
* SQL queries.
* Access tokens.
* Refresh tokens.
* Passwords.
* Password hashes.
* Internal file paths.
* Stack traces.
* Secret configuration values.

Detailed diagnostics should be recorded in protected server-side logs when appropriate, with sensitive values redacted.

# 🗁 Avoiding Account Enumeration

Authentication and registration error messages require special care.

Consider a password reset endpoint.

A response such as:

```json
{
  "message": "No account exists with this email address"
}
```

can reveal whether an account is registered.

A more privacy-preserving response is:

```json
{
  "message": "If an account exists for this address, password reset instructions will be sent"
}
```

Similarly, login errors should avoid revealing unnecessary account information.

The goal is to provide useful feedback without creating an account enumeration vulnerability.

# 🗁 Error Message Consistency Across the Application

A backend should define a standard error response format.

For example:

```json
{
  "success": false,
  "message": "Request validation failed",
  "code": "VALIDATION_ERROR",
  "errors": [
    {
      "field": "email",
      "code": "INVALID_FORMAT",
      "message": "Enter a valid email address"
    }
  ]
}
```

A shared structure can be used for different error categories:

**Validation error**

```json
{
  "success": false,
  "message": "Request validation failed",
  "code": "VALIDATION_ERROR",
  "errors": []
}
```

**Authentication error**

```json
{
  "success": false,
  "message": "Authentication required",
  "code": "UNAUTHENTICATED"
}
```

**Authorization error**

```json
{
  "success": false,
  "message": "You do not have permission to perform this action",
  "code": "FORBIDDEN"
}
```

**Resource error**

```json
{
  "success": false,
  "message": "User not found",
  "code": "USER_NOT_FOUND"
}
```

Consistency reduces frontend complexity and improves API maintainability.

# 🗁 Testing Validation Error Messages

Validation errors should be tested for both correctness and consistency.

Example using Vitest:

```javascript
import { describe, it, expect } from "vitest";
import { z } from "zod";

const createUserSchema = z.object({
  name: z.string().min(2),
  email: z.email(),
});

describe("Create user validation", () => {
  it("accepts valid data", () => {
    const result = createUserSchema.safeParse({
      name: "Muhammad",
      email: "muhammad@example.com",
    });

    expect(result.success).toBe(true);
  });

  it("rejects an invalid email", () => {
    const result = createUserSchema.safeParse({
      name: "Muhammad",
      email: "invalid",
    });

    expect(result.success).toBe(false);

    expect(result.error.issues[0].path).toEqual([
      "email",
    ]);
  });

  it("rejects a missing name", () => {
    const result = createUserSchema.safeParse({
      email: "muhammad@example.com",
    });

    expect(result.success).toBe(false);
  });
});
```

Also test:

* Error response structure.
* HTTP status codes.
* Stable application error codes.
* Nested field paths.
* Multiple validation failures.
* Unknown properties.
* Sensitive value redaction.
* Localization behavior.
* Authentication error consistency.
* Business-rule error handling.

# 🗁 Common Error Message Mistakes

* Returning only `Invalid input`.
* Returning inconsistent error structures.
* Exposing raw database errors.
* Including passwords or tokens in error responses.
* Using HTTP 500 for client validation failures.
* Making frontend applications depend on exact message wording.
* Returning unclear nested field paths.
* Mixing business-rule failures with schema validation failures.
* Revealing whether an account exists unnecessarily.
* Exposing validation library internals as a permanent API contract.
* Logging complete request bodies without redaction.
* Providing error messages that do not explain how to correct the input.

# 🗁 Best Practices

* Define a consistent error response structure.
* Include stable application-level error codes.
* Identify the invalid field.
* Use clear and actionable messages.
* Support nested field paths.
* Keep human-readable messages separate from machine-readable codes.
* Use appropriate HTTP status codes.
* Separate input validation from business-rule failures.
* Avoid exposing sensitive values.
* Avoid revealing internal implementation details.
* Redact secrets from logs.
* Consider account enumeration risks.
* Centralize validation error formatting.
* Test both the error structure and its contents.
* Document error codes as part of the API contract.

# 🗁 Key Takeaways

* Validation error messages explain why submitted data is invalid.
* Good messages should be clear, specific, actionable, consistent, and safe.
* Stable error codes make APIs easier to consume.
* Field paths help clients identify invalid properties.
* Centralized formatting prevents inconsistent error responses.
* Zod provides structured validation issues that can be transformed into public API errors.
* Validation errors are different from business-rule and authorization errors.
* HTTP status codes should accurately represent the failure.
* Error responses must not expose sensitive values or internal implementation details.
* Error handling is part of API design, not merely a debugging feature.

# 🗁 Practical Exercises

* Design a standard API validation error format.
* Create application-level validation error codes.
* Build a reusable Zod error formatter.
* Include field paths in nested validation errors.
* Return multiple validation errors in one response.
* Create reusable Express validation middleware.
* Separate validation failures from business-rule conflicts.
* Implement consistent `400` and `422` responses.
* Add a request ID to error responses.
* Implement localized validation messages.
* Prevent sensitive values from appearing in error responses.
* Test account enumeration behavior in authentication endpoints.
* Write integration tests for validation error structures.
* Document all public API error codes.

# 🗁 Further Reading

* [Zod Documentation](https://zod.dev/)
* [Express — Error Handling](https://expressjs.com/en/guide/error-handling.html)
* [MDN — HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
* [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
* [OWASP — Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html)
* [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
