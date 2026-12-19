# Express.js Production Security

Security is a fundamental requirement for production Express.js applications.

An application may work correctly during development but still contain vulnerabilities that expose user information, compromise authentication, allow unauthorized access, or make services unavailable.

Express provides a flexible middleware architecture, but developers are responsible for configuring security controls appropriately.

A secure Express application should protect against common web vulnerabilities, validate untrusted input, enforce authentication and authorization, secure HTTP communication, and manage sensitive configuration safely.

# 🗁 Why Express.js Security Matters

Express applications commonly handle sensitive information such as:

* User credentials.
* Personal information.
* Authentication tokens.
* Payment information.
* Business data.
* Administrative operations.
* Private files.

A security vulnerability can allow attackers to access, modify, or destroy this information.

Common application security threats include:

* Cross-Site Scripting (XSS).
* Cross-Site Request Forgery (CSRF).
* SQL Injection.
* NoSQL Injection.
* Broken Authentication.
* Broken Access Control.
* Server-Side Request Forgery (SSRF).
* Denial of Service (DoS).
* Security misconfiguration.
* Sensitive information exposure.

Security should be implemented across the application rather than relying on a single middleware package.

# 🗁 Keeping Dependencies Updated

Express applications depend on external packages.

Outdated dependencies may contain known security vulnerabilities.

Check installed dependencies:

```bash
npm outdated
```

Audit dependencies:

```bash
npm audit
```

Attempt to fix compatible vulnerabilities:

```bash
npm audit fix
```

Update dependencies carefully:

```bash
npm update
```

For major version upgrades, review breaking changes and test the application before deployment.

Useful practices:

* Remove unused dependencies.
* Avoid installing unnecessary packages.
* Review package maintainers and package activity.
* Commit and maintain a lockfile.
* Review security advisories.
* Automate dependency vulnerability scanning.
* Test updates before deploying them.

Do not blindly force dependency upgrades without reviewing compatibility.

# 🗁 Using Helmet

Helmet is an Express middleware package that helps configure HTTP security headers.

Install it:

```bash
npm install helmet
```

Configure it:

```javascript
import express from "express";
import helmet from "helmet";

const app = express();

app.use(helmet());
```

Helmet enables several security-related headers, depending on its configuration and version.

Examples include:

| Header | Purpose |
| --- | --- |
| `Content-Security-Policy` | Restricts permitted content sources |
| `X-Content-Type-Options` | Prevents MIME-type sniffing |
| `Strict-Transport-Security` | Encourages HTTPS connections |
| `Referrer-Policy` | Controls referrer information |
| `X-Frame-Options` | Helps control framing behavior |

Helmet provides useful defaults, but applications should review and customize policies according to their requirements.

# 🗁 Content Security Policy

Content Security Policy (CSP) is a browser security mechanism that restricts where resources can be loaded from.

It helps reduce the impact of certain Cross-Site Scripting attacks.

Example:

```javascript
app.use(
  helmet({
    contentSecurityPolicy: {
      directives: {
        defaultSrc: ["'self'"],
        scriptSrc: ["'self'"],
        styleSrc: ["'self'"],
        imgSrc: ["'self'", "data:"],
        objectSrc: ["'none'"],
        frameAncestors: ["'none'"],
      },
    },
  })
);
```

This policy restricts many resource types to the application's own origin.

Important considerations:

* Add trusted external domains only when necessary.
* Avoid unrestricted sources such as `*`.
* Avoid unsafe inline scripts when possible.
* Use nonces or hashes for legitimate inline scripts.
* Test policies before enforcing them in production.

CSP is a browser-enforced defense. It does not replace input validation or output encoding.

# 🗁 Enforcing HTTPS

HTTPS encrypts communication between clients and servers using TLS.

Without HTTPS, sensitive information may be exposed during transmission.

Production applications should use HTTPS for all public traffic.

Important information protected by HTTPS includes:

* Passwords.
* Session cookies.
* Authentication tokens.
* API request data.
* Personal information.

In many deployments, TLS terminates at a reverse proxy or load balancer.

The Express application should be configured correctly for that architecture.

For example:

```javascript
app.set("trust proxy", 1);
```

This configuration is appropriate only when the application is behind exactly one trusted proxy.

The correct value depends on the deployment topology. Do not blindly enable trust for arbitrary proxies because forwarded headers can otherwise be spoofed.

Redirect HTTP traffic to HTTPS at the trusted proxy or through an appropriately configured application-level mechanism.

# 🗁 Secure HTTP Headers

HTTP security headers provide browser-level protection against several attack categories.

Helmet configures many of these headers automatically.

You can also configure individual headers:

```javascript
app.use((req, res, next) => {
  res.setHeader("X-Content-Type-Options", "nosniff");

  res.setHeader(
    "Referrer-Policy",
    "strict-origin-when-cross-origin"
  );

  res.setHeader(
    "Permissions-Policy",
    "camera=(), microphone=(), geolocation=()"
  );

  next();
});
```

Avoid manually duplicating Helmet headers without understanding their interaction.

A security header should reflect the application's actual requirements.

# 🗁 Input Validation

All client-provided input should be treated as untrusted.

Input may come from:

* Route parameters.
* Query parameters.
* Request bodies.
* HTTP headers.
* Cookies.
* Uploaded files.

Example of basic validation:

```javascript
app.post("/users", (req, res) => {
  const { name, email } = req.body;

  if (
    typeof name !== "string" ||
    typeof email !== "string"
  ) {
    return res.status(400).json({
      message: "Invalid request data",
    });
  }

  res.status(201).json({
    message: "User created",
  });
});
```

For larger applications, use a schema validation library such as:

* Zod.
* Joi.
* class-validator.

Validation should enforce:

* Expected data types.
* Required fields.
* String length limits.
* Numeric ranges.
* Allowed values.
* Data formats.
* Object structure.

Validation helps prevent malformed data from reaching business logic and database operations.

# 🗁 SQL Injection Prevention

SQL Injection occurs when untrusted input is incorporated into SQL statements in an unsafe way.

Vulnerable example:

```javascript
const query = `
  SELECT * FROM users
  WHERE email = '${req.body.email}'
`;
```

An attacker may manipulate the SQL statement through specially crafted input.

Use parameterized queries instead:

```javascript
const query = `
  SELECT * FROM users
  WHERE email = ?
`;

const [rows] = await db.execute(query, [
  req.body.email,
]);
```

The exact parameter syntax depends on the database driver.

Additional practices:

* Use parameterized queries.
* Avoid building SQL statements through string concatenation.
* Validate user input.
* Restrict database account permissions.
* Avoid exposing database errors.
* Review ORM raw-query functionality carefully.

Input validation alone does not replace parameterized queries.

# 🗁 NoSQL Injection Prevention

NoSQL Injection occurs when untrusted input changes the meaning of database queries.

For example, an application may expect a string password but receive an object containing database operators.

Vulnerable pattern:

```javascript
const user = await User.findOne({
  email: req.body.email,
  password: req.body.password,
});
```

If input is not validated and the database layer accepts query operators, an attacker may manipulate the query.

Use explicit validation:

```javascript
const { email, password } = req.body;

if (
  typeof email !== "string" ||
  typeof password !== "string"
) {
  return res.status(400).json({
    message: "Invalid credentials format",
  });
}
```

For password authentication, retrieve the user using a validated identifier and verify the submitted password using a password-hashing library.

Never compare plaintext passwords directly with stored password hashes.

# 🗁 Cross-Site Scripting Protection

Cross-Site Scripting (XSS) occurs when an attacker injects executable content into a page viewed by another user.

Common XSS categories:

* Stored XSS.
* Reflected XSS.
* DOM-based XSS.

Example of unsafe rendering:

```javascript
const html = `
  <h1>${req.query.name}</h1>
`;

res.send(html);
```

If the value is inserted into HTML without proper encoding, an attacker may inject executable markup.

Protection strategies:

* Escape untrusted values before rendering HTML.
* Use secure template engines and their escaping features.
* Avoid inserting untrusted data through `innerHTML`.
* Use Content Security Policy.
* Sanitize HTML when rich HTML input is intentionally supported.
* Validate data at application boundaries.

For JSON APIs, return structured JSON rather than constructing HTML from untrusted values.

Remember that validation and output encoding serve different purposes.

# 🗁 Cross-Site Request Forgery Protection

Cross-Site Request Forgery (CSRF) occurs when an attacker causes a victim's browser to send an unwanted authenticated request to another application.

This is particularly relevant to applications that authenticate users through cookies automatically attached by browsers.

Protection strategies include:

* CSRF tokens.
* Appropriate `SameSite` cookie settings.
* Origin and Referer validation where appropriate.
* Requiring appropriate request methods for state-changing operations.
* Avoiding state changes through `GET` requests.

A CSRF token implementation generally requires generating a token, making it available to the legitimate client, and verifying it on state-changing requests.

`SameSite` cookies provide an additional defense but should not automatically be treated as a complete CSRF solution.

CORS is not a replacement for CSRF protection.

# 🗁 Cross-Origin Resource Sharing

Cross-Origin Resource Sharing (CORS) controls which browser origins are permitted to access resources through cross-origin requests.

Install the CORS package:

```bash
npm install cors
```

Basic configuration:

```javascript
import cors from "cors";

app.use(cors({
  origin: "https://example.com",
}));
```

For multiple trusted origins:

```javascript
const allowedOrigins = [
  "https://example.com",
  "https://admin.example.com",
];

app.use(
  cors({
    origin(origin, callback) {
      if (!origin || allowedOrigins.includes(origin)) {
        return callback(null, true);
      }

      callback(new Error("Origin not allowed"));
    },
  })
);
```

For cookie-based cross-origin requests:

```javascript
app.use(
  cors({
    origin: "https://example.com",
    credentials: true,
  })
);
```

The client must also send requests with credentials enabled.

Important considerations:

* Do not combine credentialed requests with a wildcard origin.
* Allow only trusted origins.
* Configure allowed methods and headers appropriately.
* Understand preflight requests.
* Do not use CORS as an authentication mechanism.

CORS primarily controls browser access to cross-origin responses. It does not prevent non-browser clients from calling an API.

# 🗁 Secure Cookies

Cookies may contain session identifiers or other authentication-related information.

Configure security attributes appropriately.

```javascript
res.cookie("sessionId", sessionId, {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  maxAge: 60 * 60 * 1000,
});
```

Important cookie attributes:

| Attribute | Purpose |
| --- | --- |
| `httpOnly` | Prevents JavaScript from reading the cookie |
| `secure` | Sends the cookie only over HTTPS |
| `sameSite` | Controls cross-site cookie sending |
| `maxAge` | Defines the cookie lifetime |
| `path` | Restricts the cookie path |
| `domain` | Controls the cookie domain |

For authentication cookies:

* Prefer `httpOnly`.
* Use `secure` in HTTPS production environments.
* Choose an appropriate `sameSite` policy.
* Avoid unnecessarily broad domain settings.
* Use appropriate expiration and rotation policies.
* Implement CSRF defenses where needed.

An `httpOnly` cookie reduces direct JavaScript access but does not prevent every form of XSS impact.

# 🗁 Authentication Security

Authentication verifies the identity of a user.

Common authentication approaches include:

* Session-based authentication.
* JSON Web Tokens (JWT).
* OAuth 2.0.
* OpenID Connect.

Security practices:

* Hash passwords using Argon2id or bcrypt.
* Never store plaintext passwords.
* Use strong session identifiers.
* Rotate sessions after authentication and privilege changes.
* Enforce expiration and revocation policies.
* Protect authentication endpoints from brute-force attacks.
* Use secure token storage and transmission.
* Verify token signatures and claims correctly.

Authentication and authorization are separate concerns.

Authentication determines who the user is.

Authorization determines what the user is allowed to do.

# 🗁 Authorization and Access Control

Authorization ensures that users can access only the resources and operations permitted by their roles or permissions.

Example:

```javascript
function authorizeAdmin(req, res, next) {
  if (req.user?.role !== "admin") {
    return res.status(403).json({
      message: "Forbidden",
    });
  }

  next();
}
```

Use it:

```javascript
app.delete(
  "/users/:id",
  authenticate,
  authorizeAdmin,
  deleteUser
);
```

Production authorization should also consider resource ownership and object-level permissions.

For example, an authenticated user should not automatically be allowed to access every user's private profile simply because they are logged in.

# 🗁 Rate Limiting

Rate limiting restricts how frequently a client can make requests.

It helps protect against:

* Brute-force attacks.
* Credential stuffing.
* API abuse.
* Excessive automated requests.
* Some forms of denial-of-service activity.

Install Express Rate Limit:

```bash
npm install express-rate-limit
```

Configure it:

```javascript
import { rateLimit } from "express-rate-limit";

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 100,
  standardHeaders: "draft-8",
  legacyHeaders: false,
});

app.use("/api", limiter);
```

This example allows up to 100 requests per configured window for each client key used by the limiter.

For login endpoints, use stricter limits:

```javascript
const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 5,
  message: {
    message: "Too many login attempts",
  },
});

app.use("/login", loginLimiter);
```

For distributed deployments, use a shared rate-limit store rather than relying only on process-local memory.

Also configure trusted proxy settings correctly so client IP addresses cannot be trivially spoofed through forwarded headers.

# 🗁 Request Size Limits

Large request bodies can consume excessive server memory and processing resources.

Configure reasonable limits:

```javascript
app.use(
  express.json({
    limit: "1mb",
  })
);

app.use(
  express.urlencoded({
    extended: true,
    limit: "1mb",
  })
);
```

Choose limits based on actual application requirements.

For file uploads, use dedicated upload middleware with explicit file-size limits, file-count limits, and content validation.

# 🗁 File Upload Security

File uploads can introduce serious security risks.

Potential threats include:

* Malicious executable files.
* Oversized uploads.
* Path traversal.
* MIME-type spoofing.
* Malicious documents.
* Archive bombs.
* Unauthorized file access.

Security practices:

* Set file-size limits.
* Validate file extensions.
* Inspect actual file content when appropriate.
* Generate server-side filenames.
* Store uploads outside publicly executable directories.
* Prevent path traversal.
* Restrict upload permissions.
* Scan files when the application requires it.
* Avoid trusting the client-provided MIME type.
* Enforce authorization before accessing uploaded files.

Example with Multer:

```javascript
import multer from "multer";

const upload = multer({
  storage: multer.diskStorage({
    destination: "./uploads",
    filename(req, file, callback) {
      callback(null, crypto.randomUUID());
    },
  }),
  limits: {
    fileSize: 5 * 1024 * 1024,
    files: 1,
  },
});
```

The example requires importing `randomUUID` from `node:crypto` or importing the `crypto` module.

For example:

```javascript
import { randomUUID } from "node:crypto";
```

Then use `randomUUID()` in the filename callback.

File extension checks and MIME-type checks are not sufficient on their own to establish that a file is safe.

# 🗁 Preventing Path Traversal

Path traversal occurs when attackers manipulate file paths to access files outside an intended directory.

Unsafe example:

```javascript
const filePath = `./uploads/${req.params.filename}`;
```

A malicious filename may contain path traversal sequences.

Use controlled filenames and verify resolved paths:

```javascript
import path from "node:path";

const uploadDirectory = path.resolve("uploads");

function resolveUploadPath(filename) {
  const resolvedPath = path.resolve(
    uploadDirectory,
    filename
  );

  if (!resolvedPath.startsWith(uploadDirectory + path.sep)) {
    throw new AppError("Invalid file path", 400);
  }

  return resolvedPath;
}
```

Also reject unexpected filename formats and avoid accepting arbitrary filesystem paths from clients.

# 🗁 Preventing Server-Side Request Forgery

Server-Side Request Forgery (SSRF) occurs when attackers manipulate server-side requests to access unintended resources.

For example, an application may allow users to submit a URL that the server fetches.

An attacker might attempt to make the application access:

* Internal network services.
* Cloud metadata endpoints.
* Localhost services.
* Private IP addresses.
* Restricted administrative interfaces.

Protection strategies:

* Prefer allowlists of trusted destinations.
* Validate protocols and hostnames.
* Block private and loopback IP ranges.
* Validate resolved IP addresses.
* Revalidate redirects.
* Apply network-level egress restrictions.
* Use strict request timeouts.

Simply checking whether a URL begins with `https://` is not sufficient.

DNS resolution and redirects can also affect the final destination, so SSRF defenses must account for the complete request flow.

# 🗁 Preventing Denial of Service

Denial of Service (DoS) attacks attempt to make an application unavailable by exhausting its resources.

Common causes include:

* Excessive request volume.
* Very large request bodies.
* Expensive computations.
* Slow database queries.
* Unbounded loops.
* Excessive concurrent connections.
* Slow external dependencies.

Protection strategies:

* Apply rate limiting.
* Configure request-size limits.
* Set request and dependency timeouts.
* Use pagination for large datasets.
* Optimize expensive queries.
* Limit concurrent operations.
* Monitor resource consumption.
* Use reverse proxies and infrastructure-level protections.
* Apply distributed denial-of-service protection where necessary.

Rate limiting alone cannot protect an application from every denial-of-service attack.

# 🗁 Secure Environment Variables

Sensitive configuration should not be hardcoded into application source code.

Examples include:

* Database credentials.
* JWT signing secrets.
* API keys.
* SMTP credentials.
* Encryption keys.
* Third-party service tokens.

Use environment variables:

```javascript
const config = {
  port: process.env.PORT || 3000,
  databaseUrl: process.env.DATABASE_URL,
  jwtSecret: process.env.JWT_SECRET,
};
```

For local development, a `.env` file can be loaded using a package such as `dotenv`.

```bash
npm install dotenv
```

```javascript
import "dotenv/config";
```

Production secrets should preferably be managed through a dedicated secret-management system or secure deployment environment.

Do not commit `.env` files containing secrets.

Add them to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

An example file can document required configuration without containing real secrets:

```env
PORT=3000
DATABASE_URL=
JWT_SECRET=
```

# 🗁 Secure Error Handling

Error responses should not reveal sensitive information.

Bad example:

```javascript
app.use((err, req, res, next) => {
  res.status(500).json({
    message: err.message,
    stack: err.stack,
  });
});
```

Better example:

```javascript
app.use((err, req, res, next) => {
  if (res.headersSent) {
    return next(err);
  }

  console.error({
    message: err.message,
    stack: err.stack,
    path: req.originalUrl,
  });

  res.status(err.statusCode || 500).json({
    success: false,
    message: err.isOperational
      ? err.message
      : "Internal Server Error",
  });
});
```

Detailed diagnostics should remain in server-side logs.

# 🗁 Security Middleware Ordering

Middleware registration order affects security and application behavior.

A simplified configuration:

```javascript
import express from "express";
import helmet from "helmet";
import cors from "cors";
import { rateLimit } from "express-rate-limit";

const app = express();

app.disable("x-powered-by");

app.use(helmet());

app.use(
  cors({
    origin: "https://example.com",
  })
);

app.use(
  express.json({
    limit: "1mb",
  })
);

app.use(
  rateLimit({
    windowMs: 15 * 60 * 1000,
    limit: 100,
  })
);

// Authentication and application routes
app.use("/api", apiRoutes);

// Not-found middleware
app.use(notFound);

// Error-handling middleware
app.use(errorHandler);
```

The exact order depends on the application.

For example, a reverse-proxy-aware deployment may need `trust proxy` configured before middleware that relies on the client IP address.

Some middleware may also need to run before body parsing or route handling.

Security configuration should be reviewed as a complete request-processing pipeline.

# 🗁 Security Testing

Security testing helps identify vulnerabilities before deployment.

Useful approaches include:

* Dependency vulnerability scanning.
* Static Application Security Testing (SAST).
* Dynamic Application Security Testing (DAST).
* Authentication and authorization tests.
* Input validation tests.
* File upload tests.
* Rate-limit tests.
* CORS configuration tests.
* Security header inspection.
* Penetration testing.

Useful tools include:

* npm audit.
* OWASP ZAP.
* Burp Suite.
* Snyk.
* Semgrep.

Security testing should be part of the development and deployment lifecycle.

# 🗁 Common Security Mistakes

* Exposing stack traces in production.
* Storing passwords in plaintext.
* Hardcoding secrets in source code.
* Using wildcard CORS origins with credentials.
* Trusting arbitrary proxy headers.
* Accepting unvalidated user input.
* Building SQL queries through string concatenation.
* Allowing unrestricted file uploads.
* Using weak session cookie settings.
* Forgetting object-level authorization.
* Using unlimited request bodies.
* Ignoring dependency vulnerabilities.
* Assuming Helmet alone makes an application secure.
* Treating CORS as an authentication mechanism.
* Retrying failed external operations indefinitely.

# 🗁 Production Security Checklist

**Application configuration**

* [ ] Disable unnecessary framework-identification headers.
* [ ] Configure Helmet.
* [ ] Enforce HTTPS.
* [ ] Configure trusted proxies correctly.
* [ ] Use secure environment configuration.
* [ ] Keep dependencies updated.

**Input and request security**

* [ ] Validate request bodies, parameters, and query strings.
* [ ] Configure request-size limits.
* [ ] Use parameterized database queries.
* [ ] Restrict file uploads.
* [ ] Prevent path traversal.
* [ ] Apply rate limiting.
* [ ] Configure request timeouts.

**Authentication and authorization**

* [ ] Hash passwords securely.
* [ ] Protect session cookies.
* [ ] Validate authentication tokens.
* [ ] Enforce role and permission checks.
* [ ] Verify resource ownership.
* [ ] Protect authentication endpoints.

**Browser security**

* [ ] Configure Content Security Policy.
* [ ] Configure CORS with trusted origins.
* [ ] Apply CSRF protection where required.
* [ ] Use appropriate cookie attributes.
* [ ] Avoid unsafe HTML rendering.

**Operations and monitoring**

* [ ] Use centralized error handling.
* [ ] Avoid exposing sensitive error details.
* [ ] Log security-relevant events.
* [ ] Protect logs and secrets.
* [ ] Monitor suspicious activity.
* [ ] Scan dependencies for vulnerabilities.
* [ ] Test security controls before deployment.

# 🗁 Key Takeaways

* Express.js security requires multiple layers of protection.
* Helmet helps configure important HTTP security headers.
* HTTPS protects communication between clients and servers.
* Input validation and parameterized queries help prevent injection attacks.
* Output encoding and CSP help reduce XSS risks.
* CSRF protection is important for cookie-based authentication.
* CORS controls browser cross-origin access but does not provide authentication.
* Secure cookies should use appropriate attributes.
* Authentication and authorization must be enforced independently.
* Rate limiting and request-size restrictions help protect application resources.
* File uploads and server-side URL fetching require additional security controls.
* Environment variables and secret-management systems help protect sensitive configuration.
* Security testing and dependency monitoring should be part of the production workflow.

A secure Express.js application is built through defense in depth: multiple independent security controls work together to reduce the likelihood and impact of vulnerabilities.
