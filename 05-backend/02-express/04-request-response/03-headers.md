# Express.js HTTP Headers

HTTP headers are metadata fields exchanged between clients and servers during HTTP communication.

In Express.js, headers allow an application to read information from incoming requests and configure metadata for outgoing responses.

Headers are essential for authentication, content negotiation, caching, security, cookies, API communication, and many other web application features.

# 🗁 What Are HTTP Headers?

HTTP headers are key-value pairs included in HTTP requests and responses.

They provide additional information about the message without being part of the message body.

An HTTP request may look like this:

```http
GET /api/users HTTP/1.1
Host: example.com
Accept: application/json
Authorization: Bearer <access-token>
User-Agent: Mozilla/5.0
```

An HTTP response may look like this:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store
X-Content-Type-Options: nosniff

{
  "message": "Users retrieved successfully"
}
```

Headers are generally case-insensitive, so `Content-Type` and `content-type` represent the same header name.

# 🗁 Types of HTTP Headers

HTTP headers can be grouped according to their purpose.

**Request headers**

Provide information about the incoming request.

Examples:

* `Host`
* `Accept`
* `Authorization`
* `Content-Type`
* `User-Agent`
* `Cookie`
* `Origin`
* `Referer`

**Response headers**

Provide information about the outgoing response.

Examples:

* `Content-Type`
* `Content-Length`
* `Cache-Control`
* `Set-Cookie`
* `Location`
* `ETag`
* `Access-Control-Allow-Origin`

**Representation headers**

Describe the representation being transferred, including its media type, encoding, and language.

Examples:

* `Content-Type`
* `Content-Encoding`
* `Content-Language`

**Security headers**

Control or influence browser security behavior.

Examples:

* `Content-Security-Policy`
* `Strict-Transport-Security`
* `X-Content-Type-Options`
* `Referrer-Policy`
* `Permissions-Policy`

Some headers have different roles depending on whether they appear in a request or response.

# 🗁 Reading Request Headers

Express provides several ways to access incoming request headers.

# 🗁 Using req.headers

The `req.headers` property contains the request headers as an object.

```javascript
app.get("/headers", (req, res) => {
  console.log(req.headers);

  res.json({
    headers: req.headers,
  });
});
```

Example request:

```http
GET /headers HTTP/1.1
Host: localhost:3000
Accept: application/json
User-Agent: Mozilla/5.0
```

Example output:

```javascript
{
  host: "localhost:3000",
  accept: "application/json",
  "user-agent": "Mozilla/5.0"
}
```

Header names are represented in lowercase in Node.js's normalized `req.headers` object.

Some headers may have special handling or normalization by Node.js. Use the appropriate APIs when raw header representation matters.

# 🗁 Using req.get()

The `req.get()` method retrieves a specific request header.

```javascript
app.get("/client", (req, res) => {
  const userAgent = req.get("User-Agent");
  const accept = req.get("Accept");

  res.json({
    userAgent,
    accept,
  });
});
```

You can also use `req.header()`, which is an alias of `req.get()`.

Header names are case-insensitive.

If a requested header is missing, the method returns `undefined`.

# 🗁 Common Request Headers

| Header | Purpose |
| --- | --- |
| `Host` | Identifies the target host |
| `Accept` | Specifies acceptable response media types |
| `Content-Type` | Describes the request body media type |
| `Authorization` | Carries authentication credentials |
| `User-Agent` | Identifies the client software |
| `Cookie` | Sends cookies to the server |
| `Origin` | Identifies the origin of a request |
| `Referer` | Identifies the referring URL |
| `Accept-Encoding` | Lists acceptable content encodings |
| `Accept-Language` | Lists preferred response languages |

# 🗁 Working with Authorization Headers

The `Authorization` header commonly carries credentials used to authenticate API requests.

A common format is a Bearer token.

```http
GET /api/profile HTTP/1.1
Host: example.com
Authorization: Bearer eyJhbGciOi...
```

Read the header:

```javascript
app.get("/profile", (req, res) => {
  const authorization = req.get("Authorization");

  if (!authorization) {
    return res.status(401).json({
      message: "Authorization header is required",
    });
  }

  const [scheme, token] = authorization.split(" ");

  if (scheme !== "Bearer" || !token) {
    return res.status(401).json({
      message: "Invalid authorization format",
    });
  }

  res.json({
    message: "Authorization header received",
  });
});
```

Reading a token does not authenticate the user. The application must validate the token's signature, expiration, issuer, audience, and other relevant claims before trusting it.

Authentication middleware is generally a better place for this logic.

# 🗁 Working with Content-Type

The `Content-Type` header describes the media type of the request or response body.

Common media types include:

| Content-Type | Description |
| --- | --- |
| `application/json` | JSON data |
| `application/x-www-form-urlencoded` | URL-encoded form data |
| `multipart/form-data` | Multipart form data |
| `text/plain` | Plain text |
| `text/html` | HTML document |
| `application/xml` | XML data |
| `application/pdf` | PDF document |

A client sending JSON should include:

```http
POST /api/users HTTP/1.1
Content-Type: application/json

{
  "name": "John",
  "email": "john@example.com"
}
```

Express can parse JSON requests using:

```javascript
app.use(express.json());
```

The parser must be registered before routes that access `req.body`.

# 🗁 Checking Request Content Type

Use `req.is()` to check whether the incoming request has a matching content type.

```javascript
app.post("/data", (req, res) => {
  if (!req.is("application/json")) {
    return res.status(415).json({
      message: "Only JSON requests are supported",
    });
  }

  res.json({
    message: "JSON request received",
  });
});
```

The `415 Unsupported Media Type` status indicates that the server does not support the request's media format.

Note that `req.is()` checks the request content type; it does not validate whether the body is valid JSON or whether its data satisfies your application schema.

# 🗁 Content Negotiation with Accept

The `Accept` header indicates which response media types the client can process.

Example:

```http
GET /api/data HTTP/1.1
Accept: application/json
```

Express provides `req.accepts()` for checking supported response types.

```javascript
app.get("/data", (req, res) => {
  if (req.accepts("json")) {
    return res.json({
      message: "JSON response",
    });
  }

  if (req.accepts("html")) {
    return res.send("<h1>HTML response</h1>");
  }

  res.status(406).send("Not Acceptable");
});
```

The `406 Not Acceptable` status indicates that the server cannot provide a representation matching the client's acceptable media types.

# 🗁 Reading Response Headers

Express provides `res.get()` to retrieve a response header that has been set.

```javascript
app.get("/response-headers", (req, res) => {
  res.set("X-App-Name", "Hands-on-Notes");

  const appName = res.get("X-App-Name");

  res.json({
    appName,
  });
});
```

Header names are case-insensitive.

This method is useful when inspecting response configuration before sending the response.

# 🗁 Setting Response Headers

The `res.set()` method sets one or more response headers.

**Setting a single header**

```javascript
app.get("/custom-header", (req, res) => {
  res.set("X-App-Name", "Hands-on-Notes");

  res.send("Custom header added");
});
```

**Setting multiple headers**

```javascript
app.get("/custom-headers", (req, res) => {
  res.set({
    "X-App-Name": "Hands-on-Notes",
    "X-API-Version": "1.0",
    "Cache-Control": "no-store",
  });

  res.json({
    message: "Custom headers configured",
  });
});
```

You can also use Node.js's native response methods when needed:

```javascript
res.setHeader("X-App-Name", "Hands-on-Notes");
```

For normal Express application code, `res.set()` is generally more convenient.

# 🗁 Setting Content-Type

Use `res.type()` to configure the response content type.

```javascript
app.get("/plain", (req, res) => {
  res.type("text/plain");

  res.send("Hello from Express");
});
```

HTML response:

```javascript
app.get("/html", (req, res) => {
  res.type("html");

  res.send("<h1>Welcome</h1>");
});
```

JSON response:

```javascript
app.get("/json", (req, res) => {
  res.type("json");

  res.send({
    message: "JSON response",
  });
});
```

For JSON data, `res.json()` is usually the clearer choice because it handles JSON serialization and content type automatically.

# 🗁 Custom Headers

Custom headers allow an application to provide additional metadata.

Custom response headers commonly use an application-specific prefix such as `X-`.

```javascript
app.use((req, res, next) => {
  res.set("X-Powered-By", "Hands-on-Notes");

  next();
});
```

Another example:

```javascript
app.get("/api/version", (req, res) => {
  res.set({
    "X-API-Version": "1.0",
    "X-Request-Status": "success",
  });

  res.json({
    version: "1.0",
  });
});
```

Avoid exposing internal infrastructure details through custom headers.

# 🗁 Cache-Control Header

The `Cache-Control` header defines caching behavior for browsers and intermediary caches.

**Disable caching**

```javascript
app.get("/private-data", (req, res) => {
  res.set("Cache-Control", "no-store");

  res.json({
    message: "Private data",
  });
});
```

**Allow public caching**

```javascript
app.get("/public-data", (req, res) => {
  res.set("Cache-Control", "public, max-age=3600");

  res.json({
    message: "Public data",
  });
});
```

Common directives:

| Directive | Meaning |
| --- | --- |
| `no-store` | Do not store the response |
| `no-cache` | Revalidate before reusing a stored response |
| `public` | May be stored by shared caches |
| `private` | Intended for private caches |
| `max-age=3600` | Fresh for 3600 seconds |
| `must-revalidate` | Revalidate after becoming stale |

Caching policies should reflect the sensitivity and update frequency of the response.

# 🗁 Security Headers

Security headers help control browser behavior and reduce exposure to common web vulnerabilities.

# 🗁 Content-Security-Policy

The `Content-Security-Policy` header restricts the sources from which a browser can load resources.

```javascript
app.use((req, res, next) => {
  res.set(
    "Content-Security-Policy",
    "default-src 'self'; object-src 'none'; base-uri 'self'"
  );

  next();
});
```

This example restricts resource loading to the application's own origin by default.

Real applications may need additional directives for scripts, styles, images, fonts, and API connections.

# 🗁 Strict-Transport-Security

The `Strict-Transport-Security` header instructs browsers to access the website using HTTPS for a specified period.

```javascript
app.use((req, res, next) => {
  res.set(
    "Strict-Transport-Security",
    "max-age=31536000"
  );

  next();
});
```

Only send this header over HTTPS after ensuring the application and its domain are configured for HTTPS.

The `includeSubDomains` and `preload` directives should only be enabled when the entire domain deployment is ready for them.

# 🗁 X-Content-Type-Options

The `X-Content-Type-Options` header prevents browsers from interpreting a response as a different content type from the one declared.

```javascript
app.use((req, res, next) => {
  res.set("X-Content-Type-Options", "nosniff");

  next();
});
```

This helps prevent certain MIME-type confusion attacks.

# 🗁 Referrer-Policy

The `Referrer-Policy` header controls how much referring URL information browsers send when navigating to another resource.

```javascript
app.use((req, res, next) => {
  res.set(
    "Referrer-Policy",
    "strict-origin-when-cross-origin"
  );

  next();
});
```

This policy generally sends the full referrer for same-origin requests and only the origin for cross-origin HTTPS requests.

# 🗁 Permissions-Policy

The `Permissions-Policy` header controls whether browser features are available to a document.

```javascript
app.use((req, res, next) => {
  res.set(
    "Permissions-Policy",
    "camera=(), microphone=(), geolocation=()"
  );

  next();
});
```

This example disables camera, microphone, and geolocation access for the document.

# 🗁 Using Helmet for Security Headers

Manually configuring security headers can become difficult as an application grows.

The `helmet` package provides middleware that configures several commonly used HTTP security headers.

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

Helmet provides a useful baseline, but its defaults should be reviewed against the application's requirements.

For example, Content Security Policy often needs customization for applications that load scripts, styles, fonts, or other resources from additional origins.

# 🗁 CORS Headers

Cross-Origin Resource Sharing (CORS) is a browser security mechanism controlled through HTTP response headers.

It determines whether browser JavaScript running on one origin can access resources from another origin.

Important CORS headers include:

| Header | Purpose |
| --- | --- |
| `Access-Control-Allow-Origin` | Specifies allowed origins |
| `Access-Control-Allow-Methods` | Specifies allowed HTTP methods |
| `Access-Control-Allow-Headers` | Specifies allowed request headers |
| `Access-Control-Allow-Credentials` | Allows credentials in cross-origin requests |
| `Access-Control-Expose-Headers` | Makes selected response headers accessible to browser JavaScript |
| `Access-Control-Max-Age` | Controls how long preflight results may be cached |

**Using the cors package**

Install:

```bash
npm install cors
```

Configure:

```javascript
import express from "express";
import cors from "cors";

const app = express();

app.use(
  cors({
    origin: "https://example.com",
    methods: ["GET", "POST", "PUT", "DELETE"],
    allowedHeaders: ["Content-Type", "Authorization"],
  })
);
```

CORS is not authentication or authorization. It controls browser access to cross-origin responses; non-browser clients are not restricted by browser CORS enforcement.

# 🗁 Setting Headers with Middleware

Middleware is a convenient place to configure headers that should apply to multiple routes.

```javascript
app.use((req, res, next) => {
  res.set({
    "X-App-Name": "Hands-on-Notes",
    "X-API-Version": "1.0",
    "X-Content-Type-Options": "nosniff",
  });

  next();
});
```

Every subsequent route can inherit these headers unless they are changed or the response is completed earlier.

For production security headers, prefer a maintained solution such as Helmet and configure it according to the application's deployment.

# 🗁 Header Lifecycle and Restrictions

HTTP response headers must be configured before the response headers are sent to the client.

**Correct example**

```javascript
app.get("/data", (req, res) => {
  res.set("X-App-Name", "Hands-on-Notes");

  res.json({
    message: "Headers configured successfully",
  });
});
```

**Incorrect example**

```javascript
app.get("/data", (req, res) => {
  res.send("Response sent");

  res.set("X-App-Name", "Hands-on-Notes");
});
```

The second example attempts to modify headers after the response has been sent.

Node.js will reject attempts to modify headers after they have been sent.

Use `res.headersSent` to determine whether response headers have already been sent:

```javascript
app.get("/status", (req, res) => {
  res.send("Response completed");

  console.log(res.headersSent);
});
```

The property is useful in middleware and error handlers where response state must be checked.

# 🗁 Complete Example

The following example demonstrates reading request headers and configuring response headers.

```javascript
import express from "express";
import helmet from "helmet";

const app = express();

app.use(express.json());
app.use(helmet());

app.use((req, res, next) => {
  res.set("X-App-Name", "Hands-on-Notes");

  next();
});

app.get("/api/info", (req, res) => {
  const accept = req.get("Accept");
  const userAgent = req.get("User-Agent");

  res.set({
    "X-API-Version": "1.0",
    "Cache-Control": "no-store",
  });

  res.status(200).json({
    success: true,
    request: {
      method: req.method,
      path: req.path,
      accept,
      userAgent,
    },
    response: {
      application: "Hands-on-Notes",
      version: "1.0",
    },
  });
});

app.post("/api/users", (req, res) => {
  const contentType = req.get("Content-Type");

  if (!req.is("application/json")) {
    return res.status(415).json({
      success: false,
      message: "JSON content type is required",
      receivedContentType: contentType,
    });
  }

  const { name, email } = req.body;

  if (!name || !email) {
    return res.status(400).json({
      success: false,
      message: "Name and email are required",
    });
  }

  res
    .status(201)
    .set("X-Resource-Type", "User")
    .json({
      success: true,
      data: {
        name,
        email,
      },
    });
});

app.listen(3000, () => {
  console.log("Server running at http://localhost:3000");
});
```

# 🗁 Common Mistakes

* Confusing request headers with response headers.
* Assuming header names are case-sensitive.
* Accessing request body data without configuring the appropriate parser.
* Setting response headers after sending the response.
* Trusting client-provided headers as proof of authentication.
* Using overly permissive CORS configurations.
* Exposing internal application or infrastructure details through custom headers.
* Setting caching headers without considering sensitive data.
* Enabling HSTS before HTTPS is properly configured.
* Assuming CORS protects an API from unauthorized non-browser clients.

# 🗁 Best Practices

* Use `req.get()` to read individual request headers.
* Use `res.set()` to configure response headers.
* Use appropriate content types for request and response bodies.
* Validate and authenticate credentials rather than merely reading authorization headers.
* Apply security headers through a consistent middleware strategy.
* Use Helmet as a starting point for browser security headers.
* Configure CORS with explicit trusted origins when cross-origin access is required.
* Apply appropriate caching policies to public and private responses.
* Never expose secrets or sensitive internal information in headers.
* Configure all response headers before sending the response.

# 🗁 Key Takeaways

* HTTP headers provide metadata about requests and responses.
* `req.headers` exposes incoming request headers.
* `req.get()` retrieves an individual request header.
* `res.set()` configures outgoing response headers.
* `res.get()` reads a configured response header.
* `req.is()` checks the request content type.
* `req.accepts()` supports response content negotiation.
* Security headers help control browser behavior.
* CORS headers control browser cross-origin access.
* Response headers must be configured before they are sent.

HTTP headers provide important control over how clients and servers communicate. The next topic explores cookies, which allow applications to maintain client-side state across multiple HTTP requests.
