# Express.js Built-in Middleware

Express.js provides several built-in middleware functions for common HTTP request-processing tasks.

These middleware functions eliminate the need to implement frequently required functionality manually.

They help applications handle:

* JSON request bodies.
* URL-encoded form submissions.
* Static files.
* Request parsing and content handling.

Express provides three primary built-in middleware functions:

| Middleware | Purpose |
| --- | --- |
| `express.json()` | Parses incoming JSON request bodies |
| `express.urlencoded()` | Parses URL-encoded request bodies |
| `express.static()` | Serves static files |

Understanding these middleware functions is essential for building Express applications.

# 🗁 Understanding express.json()

`express.json()` parses incoming requests containing JSON payloads.

It makes the parsed request body available through `req.body`.

Without JSON parsing middleware, Express does not automatically populate `req.body` with JSON request data.

Basic syntax:

```javascript
app.use(express.json());
```

Example:

```javascript
import express from "express";

const app = express();

app.use(express.json());

app.post("/users", (req, res) => {
  console.log(req.body);

  res.json({
    message: "User received",
    data: req.body,
  });
});

app.listen(3000);
```

Send a request:

```http
POST /users HTTP/1.1
Host: localhost:3000
Content-Type: application/json

{
  "name": "John",
  "email": "john@example.com"
}
```

The request body becomes available as:

```javascript
{
  name: "John",
  email: "john@example.com"
}
```

The route handler can access individual properties:

```javascript
app.post("/users", (req, res) => {
  const { name, email } = req.body;

  res.json({
    name,
    email,
  });
});
```

**Important:** `express.json()` parses JSON; it does not validate whether the received data satisfies your application's requirements. Validate untrusted input separately.

# 🗁 Understanding express.json() Options

`express.json()` accepts an options object.

Example:

```javascript
app.use(
  express.json({
    limit: "1mb",
    strict: true,
    type: "application/json",
  })
);
```

Important options:

| Option | Purpose |
| --- | --- |
| `limit` | Maximum request body size |
| `strict` | Restricts accepted JSON values to objects and arrays |
| `type` | Determines which content types are parsed |
| `inflate` | Controls handling of compressed request bodies |
| `reviver` | Customizes JSON value parsing |

**limit**

Controls the maximum request body size.

```javascript
app.use(
  express.json({
    limit: "10kb",
  })
);
```

This helps prevent unnecessarily large request bodies from consuming excessive resources.

The appropriate limit depends on the endpoint and expected payload size.

**strict**

By default, strict mode accepts JSON objects and arrays.

```javascript
app.use(
  express.json({
    strict: true,
  })
);
```

When strict mode is disabled, valid JSON primitive values can also be accepted.

**type**

Controls which request content types should be parsed.

```javascript
app.use(
  express.json({
    type: "application/json",
  })
);
```

Requests with matching content types are parsed by this middleware.

**reviver**

The `reviver` option is passed to `JSON.parse()`.

```javascript
app.use(
  express.json({
    reviver: (key, value) => {
      if (key === "name" && typeof value === "string") {
        return value.trim();
      }

      return value;
    },
  })
);
```

This example trims string values in properties named `name`.

Use this feature carefully. Parsing transformations should not replace proper input validation or business rules.

# 🗁 Understanding express.urlencoded()

`express.urlencoded()` parses incoming requests containing URL-encoded form data.

This format is commonly used by traditional HTML forms.

Basic syntax:

```javascript
app.use(express.urlencoded({
  extended: true,
}));
```

Example:

```javascript
import express from "express";

const app = express();

app.use(express.urlencoded({
  extended: true,
}));

app.post("/login", (req, res) => {
  const { username, password } = req.body;

  res.json({
    username,
    message: "Login request received",
  });
});

app.listen(3000);
```

An HTML form can submit data using:

```html
<form action="/login" method="POST">
  <input type="text" name="username" />
  <input type="password" name="password" />

  <button type="submit">Login</button>
</form>
```

The browser sends form data using the content type:

```text
application/x-www-form-urlencoded
```

Example encoded body:

```text
username=john&password=secret123
```

Express parses the data and makes it available through `req.body`.

The application should never treat submitted passwords as trusted or return them in API responses. Authentication must verify credentials securely.

# 🗁 Understanding the extended Option

The `extended` option controls how URL-encoded form data is parsed.

**extended: false**

Uses Node.js's simpler query-string parsing behavior.

```javascript
app.use(
  express.urlencoded({
    extended: false,
  })
);
```

**extended: true**

Uses the `qs` parsing library and supports richer nested object and array structures.

```javascript
app.use(
  express.urlencoded({
    extended: true,
  })
);
```

For example, a submitted form field might be:

```text
user[name]=John
```

With extended parsing, it can become:

```javascript
{
  user: {
    name: "John"
  }
}
```

The choice depends on the application's form-data requirements.

# 🗁 Understanding express.urlencoded() Options

Example:

```javascript
app.use(
  express.urlencoded({
    extended: true,
    limit: "100kb",
    parameterLimit: 100,
  })
);
```

Important options:

| Option | Purpose |
| --- | --- |
| `extended` | Controls simple or extended parsing |
| `limit` | Maximum request body size |
| `parameterLimit` | Maximum number of URL-encoded parameters |
| `type` | Determines which content types are parsed |
| `inflate` | Controls handling of compressed request bodies |

The `parameterLimit` option helps restrict excessive numbers of form parameters.

# 🗁 Understanding express.static()

`express.static()` serves static files from a directory.

Static files are files that the server delivers without dynamically generating their contents for each request.

Examples include:

* HTML documents.
* CSS stylesheets.
* JavaScript files.
* Images.
* Fonts.
* Downloadable documents.

Basic syntax:

```javascript
app.use(express.static("public"));
```

Project structure:

```text
project/
├── public/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── app.js
│   └── images/
│       └── logo.png
└── app.js
```

Example:

```javascript
import express from "express";

const app = express();

app.use(express.static("public"));

app.listen(3000);
```

The files become accessible through URLs:

| File | URL |
| --- | --- |
| `public/index.html` | `/index.html` |
| `public/css/style.css` | `/css/style.css` |
| `public/js/app.js` | `/js/app.js` |
| `public/images/logo.png` | `/images/logo.png` |

When a browser requests:

```text
http://localhost:3000/css/style.css
```

Express looks for the corresponding file inside the configured static directory.

The `public` directory name is not included in the URL.

# 🗁 Understanding Static Middleware Mount Paths

You can mount static files under a specific URL prefix.

Example:

```javascript
app.use(
  "/static",
  express.static("public")
);
```

Now the files are accessible through:

```text
/static/index.html
/static/css/style.css
/static/js/app.js
/static/images/logo.png
```

The URL prefix is independent of the physical directory name.

This is useful when serving assets under a dedicated path.

# 🗁 Understanding Absolute Static Paths

Relative static paths are resolved based on the process's current working directory.

This can create problems when the application is started from a different directory.

A more predictable approach is to use an absolute filesystem path.

Example using ES modules:

```javascript
import express from "express";
import path from "node:path";
import { fileURLToPath } from "node:url";

const app = express();

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

const publicDirectory = path.join(__dirname, "public");

app.use(express.static(publicDirectory));

app.listen(3000);
```

This ensures the static directory is resolved relative to the current source file rather than the process's working directory.

# 🗁 Understanding express.static() Options

`express.static()` accepts an options object.

Example:

```javascript
app.use(
  express.static("public", {
    dotfiles: "ignore",
    index: "index.html",
    maxAge: "1d",
    etag: true,
  })
);
```

Important options:

| Option | Purpose |
| --- | --- |
| `dotfiles` | Controls serving of dotfiles |
| `index` | Specifies directory index filenames |
| `maxAge` | Sets the browser cache lifetime |
| `etag` | Controls ETag generation |
| `lastModified` | Controls Last-Modified headers |
| `fallthrough` | Controls behavior when a file is not found |
| `immutable` | Adds the immutable cache directive when used with a positive `maxAge` |

**dotfiles**

Controls whether hidden files and directories are served.

```javascript
app.use(
  express.static("public", {
    dotfiles: "ignore",
  })
);
```

The available behaviors include:

* `allow` — serve dotfiles.
* `deny` — reject requests for dotfiles.
* `ignore` — ignore dotfiles and continue as if they were not found.

Avoid exposing sensitive files such as environment configuration or private keys through a public static directory.

**index**

Controls which file is served when a directory is requested.

```javascript
app.use(
  express.static("public", {
    index: "index.html",
  })
);
```

A request to the static mount root can serve `index.html`.

**maxAge**

Controls the cache lifetime through HTTP caching headers.

```javascript
app.use(
  express.static("public", {
    maxAge: "1d",
  })
);
```

This allows browsers to reuse cached files for the specified period.

For production assets with content-hashed filenames, longer cache lifetimes can be appropriate.

**immutable**

Adds the `immutable` directive to the cache-control header when a positive `maxAge` is configured.

```javascript
app.use(
  express.static("public", {
    maxAge: "1y",
    immutable: true,
  })
);
```

Use long-lived immutable caching only when asset URLs change whenever their contents change.

**etag**

Controls generation of ETag headers for static responses.

ETags help clients validate whether a cached resource has changed.

# 🗁 Understanding Middleware Order

Built-in middleware must be registered before the routes that depend on it.

Example:

```javascript
import express from "express";

const app = express();

// Parse JSON requests
app.use(express.json());

// Parse URL-encoded forms
app.use(express.urlencoded({
  extended: true,
}));

// Serve static files
app.use(express.static("public"));

// Application route
app.post("/users", (req, res) => {
  res.json({
    data: req.body,
  });
});

app.listen(3000);
```

The request body parsers must execute before the route handler if that handler needs access to `req.body`.

Static middleware can serve matching files before later routes are reached.

# 🗁 Understanding Content-Type

Request body parsing middleware uses the request's `Content-Type` header to determine whether it should process a body.

Common content types:

| Content-Type | Purpose | Middleware |
| --- | --- | --- |
| `application/json` | JSON payload | `express.json()` |
| `application/x-www-form-urlencoded` | Traditional HTML form data | `express.urlencoded()` |
| `multipart/form-data` | File uploads and form fields | Dedicated multipart parser |
| `text/plain` | Plain text payload | A suitable text parser, if required |

For example:

```http
POST /users
Content-Type: application/json
```

This request can be parsed by `express.json()`.

However:

```http
POST /users
Content-Type: multipart/form-data
```

is not parsed into uploaded files by `express.json()` or `express.urlencoded()`.

Multipart form data requires a dedicated parser or upload middleware, such as Multer.

File uploads are covered separately in the backend file-processing curriculum.

# 🗁 Understanding req.body

The body parsing middleware populates `req.body` when it successfully parses a supported request body.

Example:

```javascript
app.use(express.json());

app.post("/products", (req, res) => {
  const { name, price } = req.body;

  res.json({
    name,
    price,
  });
});
```

Remember that `req.body` is user-controlled input.

Always validate its structure and values before using them.

For example, a request might contain:

```json
{
  "name": "Laptop",
  "price": "not-a-number"
}
```

A parser can successfully parse this JSON, but the application must still reject an invalid price.

# 🗁 Understanding JSON and URL-Encoded Parsing Together

An application can support both JSON clients and traditional HTML forms.

Example:

```javascript
import express from "express";

const app = express();

app.use(express.json());

app.use(
  express.urlencoded({
    extended: true,
  })
);

app.post("/register", (req, res) => {
  res.json({
    received: req.body,
  });
});

app.listen(3000);
```

JSON request:

```http
POST /register
Content-Type: application/json

{
  "name": "John",
  "email": "john@example.com"
}
```

URL-encoded request:

```http
POST /register
Content-Type: application/x-www-form-urlencoded

name=John&email=john%40example.com
```

Both requests can be handled by the same route.

# 🗁 Common Built-in Middleware Mistakes

**Forgetting express.json()**

`req.body` may be undefined when a route expects a JSON payload but the JSON parser has not been registered.

**Registering body parsers after routes**

The route handler may execute before the parser gets an opportunity to populate `req.body`.

**Expecting express.json() to parse multipart data**

JSON middleware does not handle multipart file uploads.

Use a dedicated multipart parser.

**Using incorrect Content-Type headers**

A parser may skip a request if its content type does not match the middleware configuration.

**Serving sensitive files through express.static()**

Never place private credentials, environment files, or internal configuration in a publicly served directory.

**Using overly permissive body limits**

Large request bodies can consume excessive memory and processing resources.

Choose limits appropriate to the endpoint.

**Assuming parsed data is valid**

Successful parsing does not guarantee valid application data.

Use schema validation and business-rule validation.

**Using relative static paths carelessly**

A relative directory path depends on the process's working directory.

Use a reliable absolute path when deployment environments may start the application from different locations.

# 🗁 Best Practices

* Register `express.json()` when the application accepts JSON requests.
* Register `express.urlencoded()` when handling URL-encoded form submissions.
* Configure appropriate request body limits.
* Validate every untrusted request body.
* Use `express.static()` only for files intended to be publicly accessible.
* Keep private configuration and credentials outside public directories.
* Use absolute static directory paths for predictable deployment behavior.
* Configure caching appropriately for production assets.
* Use dedicated middleware for multipart file uploads.
* Register parsing middleware before dependent routes.
* Avoid parsing request formats the application does not need.
* Keep request parsing separate from business validation.

# 🗁 Practical Exercises

* Create an Express application using `express.json()`.
* Build a POST endpoint that receives JSON data.
* Parse URL-encoded form submissions.
* Compare `extended: true` and `extended: false`.
* Configure a request body size limit.
* Create a public directory and serve its files.
* Mount static files under `/assets`.
* Configure an absolute static directory path.
* Experiment with static caching options.
* Configure dotfile handling.
* Submit JSON and URL-encoded requests to the same endpoint.
* Validate parsed request data using a schema validation library.
* Test what happens when the request uses an unsupported content type.

# 🗁 Key Takeaways

* Express provides built-in middleware for common request-processing tasks.
* `express.json()` parses JSON request bodies.
* `express.urlencoded()` parses URL-encoded form submissions.
* `express.static()` serves publicly accessible static files.
* Body parsers populate `req.body` for supported request formats.
* Middleware must be registered before routes that depend on it.
* The `extended` option controls URL-encoded parsing behavior.
* Static middleware supports mount paths, caching, and other configuration options.
* Multipart file uploads require dedicated parsing middleware.
* Parsing does not replace validation.
* Never expose sensitive files through a public static directory.
