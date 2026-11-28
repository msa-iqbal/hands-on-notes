# Input Validation

Input validation is the process of checking data received by an application to ensure that it satisfies predefined requirements before the application processes or stores it.

Backend applications receive input from multiple sources:

* HTTP request bodies.
* URL route parameters.
* Query parameters.
* Request headers.
* Cookies.
* File uploads.
* Message queues.
* External APIs.
* Database records.

Every external input should be treated as untrusted until its validity has been established.

For example, consider a user registration endpoint:

```http
POST /api/users
Content-Type: application/json
```

Request:

```json
{
  "name": "Muhammad",
  "email": "muhammad@example.com",
  "age": 25
}
```

The backend should verify that:

* `name` is a string.
* `name` is not empty.
* `email` has an acceptable email format.
* `age` is an integer.
* `age` falls within the application's accepted range.
* Required properties are present.
* Unexpected properties are handled according to the API contract.

Input validation prevents malformed or unacceptable data from entering the application's business logic.

# 🗁 Why Input Validation Matters

Applications cannot assume that incoming data is correct.

A frontend may validate its forms, but clients can bypass frontend validation by using:

* Browser developer tools.
* Postman.
* Insomnia.
* cURL.
* Custom scripts.
* Direct HTTP requests.
* Modified mobile applications.

For example, a frontend may restrict an age field to positive numbers, but an attacker can submit:

```json
{
  "name": "Muhammad",
  "age": -500
}
```

If the backend accepts the value without validation, incorrect data may enter the database.

Input validation helps protect:

* Data integrity.
* Application stability.
* Business rules.
* API contracts.
* Database operations.
* Security boundaries.

# 🗁 Sources of User Input

Backend applications must validate all relevant request components.

**Request Body**

Contains data submitted through POST, PUT, or PATCH requests.

Example:

```json
{
  "name": "Muhammad",
  "email": "muhammad@example.com"
}
```

Express:

```javascript
app.use(express.json());

app.post("/api/users", (req, res) => {
  const { name, email } = req.body;
});
```

**Route Parameters**

Route parameters identify resources or specific records.

Example:

```text
GET /api/users/123
```

Express:

```javascript
app.get("/api/users/:id", (req, res) => {
  const userId = req.params.id;
});
```

The backend should validate that `id` has the expected format.

**Query Parameters**

Query parameters modify or filter a request.

Example:

```text
GET /api/products?page=2&limit=20
```

Express:

```javascript
app.get("/api/products", (req, res) => {
  const { page, limit } = req.query;
});
```

Query parameters arrive as untrusted input and may have unexpected types or values.

**Request Headers**

Headers contain metadata about the request.

Example:

```http
Authorization: Bearer token-value
Content-Type: application/json
```

Applications should validate headers when they influence authentication, routing, content negotiation, or other security-sensitive behavior.

**Cookies**

Cookies may contain session identifiers, preferences, or other client-provided values.

Example:

```http
Cookie: session_id=abc123
```

Cookies must not be trusted merely because they were previously issued by the server. Authentication cookies must be verified through the application's session or token validation process.

**File Uploads**

Uploaded files require validation of:

* File size.
* File type.
* File extension.
* Actual file content.
* File signature where appropriate.
* File name.
* Storage destination.

Never rely exclusively on the filename or client-provided MIME type.

# 🗁 Type Validation

Type validation verifies that a value has the expected data type.

Common JavaScript types include:

* String.
* Number.
* Boolean.
* Array.
* Object.
* Null.
* Undefined.

Example:

```javascript
function validateName(name) {
  return typeof name === "string";
}

function validateAge(age) {
  return typeof age === "number";
}
```

However, JavaScript has several type-related edge cases.

For example:

```javascript
typeof null;
// "object"
```

And:

```javascript
typeof [];
// "object"
```

Therefore, object and array validation requires additional checks.

Example:

```javascript
function isPlainObject(value) {
  return (
    value !== null &&
    typeof value === "object" &&
    !Array.isArray(value)
  );
}

function isArray(value) {
  return Array.isArray(value);
}
```

For numeric values, `typeof` alone is insufficient.

```javascript
typeof NaN;
// "number"
```

Use `Number.isFinite()` when a finite number is required.

```javascript
function isValidNumber(value) {
  return (
    typeof value === "number" &&
    Number.isFinite(value)
  );
}
```

# 🗁 Required Field Validation

Required field validation checks whether mandatory properties are present and contain acceptable values.

Example:

```javascript
function validateUser(data) {
  const errors = [];

  if (!data.name) {
    errors.push("Name is required");
  }

  if (!data.email) {
    errors.push("Email is required");
  }

  if (!data.password) {
    errors.push("Password is required");
  }

  return errors;
}
```

This example checks truthiness, but truthiness alone is not sufficient for reliable validation.

For example:

```javascript
Boolean(0);     // false
Boolean(false); // false
Boolean("");    // false
```

A required boolean field may legitimately contain `false`, and a required numeric field may legitimately contain `0`.

A more precise approach checks the expected type and value separately.

```javascript
function validateUser(data) {
  const errors = [];

  if (
    typeof data.name !== "string" ||
    data.name.trim() === ""
  ) {
    errors.push("Name is required");
  }

  if (
    typeof data.email !== "string" ||
    data.email.trim() === ""
  ) {
    errors.push("Email is required");
  }

  if (
    typeof data.password !== "string" ||
    data.password.length === 0
  ) {
    errors.push("Password is required");
  }

  return errors;
}
```

# 🗁 String Validation

String validation checks the content and length of textual input.

Common rules include:

* Required or optional.
* Minimum length.
* Maximum length.
* Allowed characters.
* Expected format.
* Whitespace handling.
* Case normalization.

Example:

```javascript
function validateUsername(username) {
  if (typeof username !== "string") {
    return false;
  }

  const normalized = username.trim();

  return (
    normalized.length >= 3 &&
    normalized.length <= 30
  );
}
```

A username can also be restricted using a regular expression.

```javascript
const usernamePattern = /^[a-zA-Z0-9_]+$/;

function isValidUsername(username) {
  return (
    typeof username === "string" &&
    usernamePattern.test(username)
  );
}
```

This permits:

* Letters.
* Numbers.
* Underscores.

It rejects:

* Spaces.
* Hyphens.
* Special characters.

Choose character rules according to the application's requirements rather than assuming every username must follow the same format.

# 🗁 Number Validation

Numeric validation checks whether a value is a valid number and satisfies its range constraints.

Example:

```javascript
function validateAge(age) {
  return (
    Number.isInteger(age) &&
    age >= 18 &&
    age <= 120
  );
}
```

Important JavaScript numeric checks:

| Method | Purpose |
| --- | --- |
| `Number.isFinite()` | Checks for finite numbers |
| `Number.isInteger()` | Checks for integers |
| `Number.isSafeInteger()` | Checks integers within JavaScript's safe integer range |
| `Number.isNaN()` | Checks whether a value is NaN |

Example:

```javascript
Number.isFinite(25);       // true
Number.isFinite(Infinity); // false

Number.isInteger(25);      // true
Number.isInteger(25.5);    // false

Number.isSafeInteger(100); // true
```

# 🗁 Numeric Input Conversion

HTTP query parameters and route parameters are commonly represented as strings.

For example:

```text
GET /api/products?page=2&limit=20
```

Express:

```javascript
const { page, limit } = req.query;

console.log(typeof page);
// "string"
```

Convert values explicitly before applying numeric validation.

```javascript
const page = Number(req.query.page);
const limit = Number(req.query.limit);

if (
  !Number.isSafeInteger(page) ||
  !Number.isSafeInteger(limit) ||
  page < 1 ||
  limit < 1 ||
  limit > 100
) {
  return res.status(400).json({
    message: "Invalid pagination parameters",
  });
}
```

Be aware that JavaScript conversion has edge cases:

```javascript
Number("");      // 0
Number("   ");   // 0
Number("abc");   // NaN
Number("10.5");  // 10.5
```

If empty values should be rejected, check the original string before conversion.

# 🗁 Boolean Validation

Boolean validation ensures that a value is actually `true` or `false`.

Example:

```javascript
function validatePublished(value) {
  return typeof value === "boolean";
}
```

Do not assume that these values are equivalent:

```javascript
true
"true"
1
"1"
```

They have different JavaScript types.

For query parameters, an explicit conversion policy may be appropriate:

```javascript
function parseBoolean(value) {
  if (value === "true") {
    return true;
  }

  if (value === "false") {
    return false;
  }

  return undefined;
}
```

This avoids accidentally treating unexpected values as valid booleans.

# 🗁 Array Validation

Array validation checks whether a value is an array and whether its elements satisfy the required rules.

Example:

```javascript
function validateTags(tags) {
  return (
    Array.isArray(tags) &&
    tags.every(
      (tag) =>
        typeof tag === "string" &&
        tag.trim().length > 0
    )
  );
}
```

Additional array constraints may include:

* Minimum item count.
* Maximum item count.
* Unique elements.
* Allowed element types.
* Nested object validation.

Example:

```javascript
function validateProductIds(ids) {
  return (
    Array.isArray(ids) &&
    ids.length >= 1 &&
    ids.length <= 50 &&
    ids.every(Number.isSafeInteger)
  );
}
```

If uniqueness matters:

```javascript
function hasUniqueValues(values) {
  return new Set(values).size === values.length;
}
```

# 🗁 Object Validation

Object validation verifies that an incoming value is an object with the expected properties.

Example:

```javascript
function validateAddress(address) {
  if (
    address === null ||
    typeof address !== "object" ||
    Array.isArray(address)
  ) {
    return false;
  }

  return (
    typeof address.street === "string" &&
    typeof address.city === "string" &&
    typeof address.country === "string"
  );
}
```

A production validation strategy should also consider:

* Missing properties.
* Unexpected properties.
* Nested object structures.
* Maximum nesting depth.
* Property types.
* Property constraints.

Do not assume that an object is safe merely because it contains the expected fields.

# 🗁 Enum and Allowed Value Validation

Some fields must contain one value from a predefined set.

Example:

```javascript
const allowedStatuses = [
  "pending",
  "approved",
  "rejected",
];

function validateStatus(status) {
  return allowedStatuses.includes(status);
}
```

For example, an order status should not accept arbitrary values such as:

```json
{
  "status": "hacked"
}
```

The allowed values should be defined by the application's domain model.

TypeScript can also describe these values at compile time, but runtime validation is still required for incoming data.

```typescript
type OrderStatus =
  | "pending"
  | "approved"
  | "rejected";
```

This type does not automatically validate JSON received from an HTTP client.

# 🗁 Email Validation

Email validation checks whether an email address has an acceptable structure.

A basic format check:

```javascript
function isValidEmail(email) {
  if (typeof email !== "string") {
    return false;
  }

  const pattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

  return pattern.test(email);
}
```

This is a practical basic check, not a complete implementation of the email address standards.

For production applications:

* Use a maintained email validation library when needed.
* Normalize addresses according to a documented policy.
* Enforce a maximum length.
* Do not assume that a syntactically valid address exists.
* Verify ownership through an email confirmation process.

Email format validation cannot prove that a mailbox belongs to the user.

# 🗁 Date and Time Validation

Date validation ensures that an input represents a valid date or timestamp in the expected format.

Example:

```javascript
function isValidDate(value) {
  if (typeof value !== "string") {
    return false;
  }

  const date = new Date(value);

  return !Number.isNaN(date.getTime());
}
```

However, JavaScript date parsing accepts several formats and may normalize invalid-looking calendar values.

For strict date-only input, define the expected format explicitly.

For example, an API may require:

```text
YYYY-MM-DD
```

A strict date validation approach:

```javascript
function isValidDateOnly(value) {
  if (
    typeof value !== "string" ||
    !/^\d{4}-\d{2}-\d{2}$/.test(value)
  ) {
    return false;
  }

  const [year, month, day] = value.split("-").map(Number);

  const date = new Date(
    Date.UTC(year, month - 1, day)
  );

  return (
    date.getUTCFullYear() === year &&
    date.getUTCMonth() === month - 1 &&
    date.getUTCDate() === day
  );
}
```

This verifies that the date is a real calendar date rather than merely matching a string pattern.

Date-time validation should also consider time zones and the expected timestamp format.

# 🗁 URL Validation

URL validation checks whether a supplied value is a valid URL according to the application's requirements.

JavaScript provides the `URL` class.

```javascript
function isValidUrl(value) {
  if (typeof value !== "string") {
    return false;
  }

  try {
    const url = new URL(value);

    return (
      url.protocol === "https:" ||
      url.protocol === "http:"
    );
  } catch {
    return false;
  }
}
```

For some applications, additional restrictions are necessary.

For example:

* Allow only HTTPS.
* Restrict destination hostnames.
* Reject private network destinations.
* Restrict allowed ports.
* Prevent unsafe redirect destinations.

If a backend fetches a user-provided URL, additional protections against Server-Side Request Forgery (SSRF) are necessary. A syntactically valid URL is not necessarily a safe destination.

# 🗁 Length Validation

Length validation prevents excessively short or long values.

Example:

```javascript
function validateDescription(description) {
  return (
    typeof description === "string" &&
    description.length >= 10 &&
    description.length <= 500
  );
}
```

Be aware that JavaScript's string `.length` counts UTF-16 code units, not necessarily user-perceived characters.

For some applications, Unicode-aware character counting may be more appropriate.

Length limits should be defined for:

* Usernames.
* Names.
* Email addresses.
* Passwords.
* Descriptions.
* Search queries.
* Comments.
* File metadata.

Also enforce request body size limits independently of individual field limits.

# 🗁 Regular Expression Validation

Regular expressions are useful for checking structured string formats.

Example phone number pattern:

```javascript
const phonePattern = /^\+?[1-9]\d{7,14}$/;

function isValidPhoneNumber(value) {
  return (
    typeof value === "string" &&
    phonePattern.test(value)
  );
}
```

Regular expressions can validate:

* Usernames.
* Postal codes.
* Identifiers.
* Phone number formats.
* Date string structures.
* Reference codes.

However, a regular expression should not be treated as a complete validator for every complex standard.

For example, phone number validity may require country-specific rules and normalization.

Avoid unnecessarily complex regular expressions that may introduce catastrophic backtracking and Regular Expression Denial of Service (ReDoS).

# 🗁 Trimming and Normalization

Input normalization transforms data into a consistent representation.

Example:

```javascript
function normalizeUserInput(data) {
  return {
    name: data.name.trim(),
    email: data.email.trim().toLowerCase(),
  };
}
```

Normalization can help prevent accidental differences caused by whitespace or inconsistent casing.

However, normalization must be appropriate for the data.

For example:

* Trimming a person's display name may be reasonable.
* Lowercasing an email address is a common account policy, but email address semantics should be considered.
* Lowercasing a password is incorrect because passwords are case-sensitive.
* Removing all special characters from a name may destroy legitimate user data.

Validate values before or during normalization according to the intended policy.

# 🗁 Rejecting Unexpected Properties

Applications should define how to handle properties that are not part of the expected request contract.

Example:

```json
{
  "name": "Muhammad",
  "email": "muhammad@example.com",
  "role": "admin"
}
```

If the registration endpoint does not allow users to assign their own roles, the backend must not blindly persist the `role` property.

A secure approach is to explicitly select allowed fields:

```javascript
const userData = {
  name: req.body.name,
  email: req.body.email,
};
```

Schema validation can also reject unknown properties.

For security-sensitive operations, never rely on unrestricted object spreading:

```javascript
const user = await User.create(req.body);
```

This can create mass-assignment vulnerabilities if the database model contains additional privileged properties.

# 🗁 Input Validation Middleware in Express

Express middleware can centralize validation logic.

Example:

```javascript
function validateUser(req, res, next) {
  const { name, email, age } = req.body;

  const errors = [];

  if (
    typeof name !== "string" ||
    name.trim().length < 2
  ) {
    errors.push({
      field: "name",
      message: "Name must contain at least 2 characters",
    });
  }

  if (
    typeof email !== "string" ||
    !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)
  ) {
    errors.push({
      field: "email",
      message: "Invalid email address",
    });
  }

  if (
    !Number.isInteger(age) ||
    age < 18 ||
    age > 120
  ) {
    errors.push({
      field: "age",
      message: "Age must be between 18 and 120",
    });
  }

  if (errors.length > 0) {
    return res.status(400).json({
      message: "Validation failed",
      errors,
    });
  }

  next();
}
```

Use it in a route:

```javascript
app.post(
  "/api/users",
  validateUser,
  async (req, res) => {
    res.status(201).json({
      message: "User data is valid",
    });
  }
);
```

This approach works for small examples, but large applications should generally use reusable schema validation rather than duplicating manual checks across many routes.

# 🗁 Request Size Validation

Input validation must also consider the amount of data submitted.

An attacker may send an excessively large request body to consume server resources.

Express JSON body parsing can enforce a size limit:

```javascript
app.use(
  express.json({
    limit: "100kb",
  })
);
```

For URL-encoded forms:

```javascript
app.use(
  express.urlencoded({
    extended: true,
    limit: "100kb",
  })
);
```

The correct limits depend on the application.

For large file uploads, use dedicated upload handling with explicit file-size and storage limits rather than increasing the general JSON request limit.

# 🗁 Validation Error Structure

A consistent validation response makes API errors easier to consume.

Example:

```json
{
  "message": "Validation failed",
  "errors": [
    {
      "field": "name",
      "message": "Name is required"
    },
    {
      "field": "email",
      "message": "Invalid email address"
    },
    {
      "field": "age",
      "message": "Must be a positive integer"
    }
  ]
}
```

A useful validation error should identify:

* Which field failed.
* Why the field failed.
* What kind of value is expected.

Avoid including:

* Password values.
* Authentication tokens.
* Sensitive personal information.
* Internal stack traces.
* Database implementation details.

# 🗁 Testing Input Validation

Input validation should be tested with both valid and invalid values.

Example test scenarios for a user registration endpoint:

| Test case | Input | Expected result |
| --- | --- | --- |
| Valid input | Correct values | Accepted |
| Missing name | `name` omitted | Rejected |
| Empty name | `name: ""` | Rejected |
| Wrong email format | `email: "invalid"` | Rejected |
| Negative age | `age: -5` | Rejected |
| Decimal age | `age: 20.5` | Rejected |
| String age | `age: "twenty"` | Rejected |
| Unexpected property | `role: "admin"` | Rejected or ignored according to policy |
| Null name | `name: null` | Rejected |
| Excessive request body | Body exceeds configured limit | Rejected |

Example integration test:

```javascript
import request from "supertest";
import { describe, it, expect } from "vitest";
import app from "../src/app.js";

describe("POST /api/users", () => {
  it("rejects an invalid email", async () => {
    const response = await request(app)
      .post("/api/users")
      .send({
        name: "Muhammad",
        email: "invalid-email",
        age: 25,
      });

    expect(response.status).toBe(400);

    expect(response.body.message).toBe(
      "Validation failed"
    );
  });
});
```

The application should export its Express instance separately from the code that starts the HTTP server so integration tests can exercise routes without binding to a production port.

# 🗁 Common Input Validation Mistakes

* Validating only frontend input.
* Checking only whether a property exists.
* Treating all falsy values as invalid.
* Using `typeof` without considering JavaScript edge cases.
* Accepting `NaN` and infinite numbers.
* Forgetting to convert query parameters.
* Trusting client-provided identifiers.
* Accepting unexpected privileged properties.
* Using overly permissive regular expressions.
* Assuming a valid email format proves mailbox ownership.
* Treating a valid URL as a safe network destination.
* Ignoring request size limits.
* Normalizing passwords or other case-sensitive data incorrectly.
* Returning sensitive submitted values in error responses.
* Duplicating validation logic across controllers.
* Assuming TypeScript types perform runtime validation.

# 🗁 Input Validation Best Practices

* Validate every untrusted input boundary.
* Define explicit accepted data types.
* Validate required and optional fields separately.
* Apply minimum and maximum length constraints.
* Enforce numeric ranges and safe integer requirements.
* Validate arrays and nested objects recursively.
* Use allowlists for enumerated values.
* Parse query and route parameters explicitly.
* Normalize input according to documented rules.
* Reject or explicitly handle unexpected properties.
* Enforce request body and file size limits.
* Use schema validation libraries for complex applications.
* Keep validation separate from business logic.
* Return consistent validation errors.
* Test edge cases and malicious input.
* Use database constraints as an additional integrity layer.

# 🗁 Key Takeaways

* Input validation ensures that incoming data satisfies application requirements.
* All client-controlled input must be treated as untrusted.
* Validate request bodies, route parameters, query parameters, headers, cookies, and files.
* JavaScript type checking has important edge cases.
* Numeric conversion must be followed by proper validation.
* Regular expressions are useful for structured input but are not universal validators.
* Normalization and validation have different responsibilities.
* Rejecting unexpected properties helps prevent mass-assignment vulnerabilities.
* Express middleware can centralize validation.
* Request size limits help protect application resources.
* Backend validation remains necessary even when frontend validation exists.

# 🗁 Practical Exercises

* Create a user registration endpoint in Express.
* Validate required fields and data types.
* Add username length and character restrictions.
* Validate email format.
* Validate integer and numeric ranges.
* Validate boolean query parameters.
* Validate arrays containing product IDs.
* Validate nested address objects.
* Add an allowlist for order statuses.
* Implement strict date-only validation.
* Validate URL schemes and allowed destinations.
* Reject unexpected request properties.
* Add request body size limits.
* Create reusable validation middleware.
* Write integration tests for valid, invalid, missing, and unexpected input.
* Verify that invalid data never reaches the service or database layer.

# 🗁 Further Reading

* [OWASP — Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
* [MDN — JavaScript Data Types](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)
* [MDN — Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)
* [MDN — URL API](https://developer.mozilla.org/en-US/docs/Web/API/URL)
* [Express — API Reference](https://expressjs.com/en/5x/api.html)
* [Zod Documentation](https://zod.dev/)
