# Node.js URL Module

The Node.js URL module provides utilities for parsing, constructing, modifying, and resolving URLs.

A URL (Uniform Resource Locator) identifies a resource and describes how to access it.

URLs are essential in backend development because applications frequently process HTTP requests, query parameters, API endpoints, redirects, and external resource addresses.

Node.js provides URL functionality through the built-in `node:url` module.

# 🗁 What Is the URL Module?

The URL module allows developers to work with URLs using structured objects instead of manually manipulating URL strings.

It provides functionality for:

* Parsing URLs.
* Creating URL objects.
* Reading URL components.
* Modifying URL components.
* Managing query parameters.
* Resolving relative URLs.
* Converting between URL objects and strings.
* Converting file paths into file URLs.
* Converting file URLs into filesystem paths.

Example:

```javascript
const url = new URL("https://example.com/users?page=2");

console.log(url.hostname);
console.log(url.pathname);
console.log(url.search);
```

Output:

```text
example.com
/users
?page=2
```

The URL API is particularly useful when building HTTP servers, REST APIs, authentication systems, and integrations with external services.

# 🗁 Importing the URL Module

Node.js provides URL functionality globally through the WHATWG URL API.

You can use `URL` and `URLSearchParams` without importing them.

Example:

```javascript
const url = new URL("https://example.com");

console.log(url.hostname);
```

You can also explicitly import them from the built-in module.

**ES Modules**

```javascript
import {
  URL,
  URLSearchParams,
  fileURLToPath,
  pathToFileURL,
} from "node:url";
```

**CommonJS**

```javascript
const {
  URL,
  URLSearchParams,
  fileURLToPath,
  pathToFileURL,
} = require("node:url");
```

Using `node:url` makes the source of these APIs explicit.

# 🗁 What Is a URL?

A URL identifies the location of a resource and specifies the protocol used to access it.

Consider:

```text
https://api.example.com:8080/users?id=10#profile
```

Its components are:

| Component | Value | Description |
| --- | --- | --- |
| Protocol | `https:` | Communication scheme |
| Hostname | `api.example.com` | Server hostname |
| Port | `8080` | Server port |
| Pathname | `/users` | Resource path |
| Search | `?id=10` | Query string |
| Hash | `#profile` | Fragment identifier |

A URL can also contain credentials, depending on the URL scheme.

For example:

```text
https://username:password@example.com/
```

Embedding credentials in URLs is generally discouraged because URLs may be recorded in logs, browser history, and other systems.

# 🗁 Creating a URL Object

The `URL` constructor creates a structured URL object.

Example:

```javascript
const url = new URL("https://example.com/users");

console.log(url);
```

You can access individual components through properties.

```javascript
const url = new URL(
  "https://api.example.com:8080/users?id=10"
);

console.log(url.protocol);
console.log(url.hostname);
console.log(url.port);
console.log(url.pathname);
console.log(url.search);
```

Output:

```text
https:
api.example.com
8080
/users
?id=10
```

The URL object validates and normalizes URL input according to URL parsing rules.

Invalid URL input generally causes the constructor to throw a `TypeError`.

# 🗁 URL Constructor with a Base URL

The `URL` constructor accepts a second argument representing a base URL.

This allows relative URLs to be resolved.

Example:

```javascript
const url = new URL(
  "/users",
  "https://example.com"
);

console.log(url.href);
```

Output:

```text
https://example.com/users
```

**Resolving Relative Paths**

```javascript
const base = "https://example.com/api/";

console.log(new URL("users", base).href);
console.log(new URL("products", base).href);
console.log(new URL("../images", base).href);
```

Output:

```text
https://example.com/api/users
https://example.com/api/products
https://example.com/images
```

**Important: Trailing Slash Behavior**

Relative URL resolution follows standard URL rules.

```javascript
const base = "https://example.com/api";

console.log(new URL("users", base).href);
```

Output:

```text
https://example.com/users
```

Because the base URL does not end with `/`, its final segment is treated as the last path component rather than a directory.

Use a trailing slash when the base should represent a directory.

# 🗁 URL Properties

The URL object exposes properties for accessing and modifying URL components.

Consider:

```javascript
const url = new URL(
  "https://user:pass@example.com:8080/products?id=10#details"
);
```

Common properties:

| Property | Description |
| --- | --- |
| `href` | Complete serialized URL |
| `origin` | Scheme, hostname, and port |
| `protocol` | URL scheme |
| `username` | Username component |
| `password` | Password component |
| `host` | Hostname and port |
| `hostname` | Hostname only |
| `port` | Port number |
| `pathname` | Path component |
| `search` | Query string including `?` |
| `searchParams` | URLSearchParams object |
| `hash` | Fragment including `#` |

Example:

```javascript
console.log(url.href);
console.log(url.origin);
console.log(url.protocol);
console.log(url.username);
console.log(url.hostname);
console.log(url.port);
console.log(url.pathname);
console.log(url.search);
console.log(url.hash);
```

Output:

```text
https://user:pass@example.com:8080/products?id=10#details
https://example.com:8080
https:
user
example.com
8080
/products
?id=10
#details
```

The `origin` property does not include credentials, pathname, query parameters, or fragments.

# 🗁 Modifying URL Properties

URL properties can be modified directly.

Example:

```javascript
const url = new URL("https://example.com/users");

url.hostname = "api.example.com";
url.pathname = "/products";
url.port = "3000";

console.log(url.href);
```

Output:

```text
https://api.example.com:3000/products
```

**Changing the Protocol**

```javascript
const url = new URL("http://example.com");

url.protocol = "https:";

console.log(url.href);
```

Output:

```text
https://example.com/
```

**Changing the Hash**

```javascript
const url = new URL("https://example.com/users");

url.hash = "profile";

console.log(url.href);
```

Output:

```text
https://example.com/users#profile
```

The URL object automatically handles serialization and relevant encoding.

# 🗁 URLSearchParams

`URLSearchParams` provides methods for working with URL query parameters.

Query parameters are commonly used for:

* Search filters.
* Pagination.
* Sorting.
* Resource identifiers.
* API options.
* Tracking information.

Example:

```javascript
const params = new URLSearchParams("name=John&age=25");

console.log(params.get("name"));
console.log(params.get("age"));
```

Output:

```text
John
25
```

# 🗁 URLSearchParams Methods

**get()**

Returns the first value associated with a parameter.

```javascript
const params = new URLSearchParams("name=John&age=25");

console.log(params.get("name"));
```

Output:

```text
John
```

**getAll()**

Returns all values associated with a parameter.

```javascript
const params = new URLSearchParams(
  "tag=node&tag=javascript&tag=backend"
);

console.log(params.getAll("tag"));
```

Output:

```text
["node", "javascript", "backend"]
```

**set()**

Sets a parameter value.

If the parameter already exists multiple times, `set()` replaces the first occurrence and removes the remaining occurrences.

```javascript
const params = new URLSearchParams("name=John&age=25");

params.set("name", "David");

console.log(params.toString());
```

Output:

```text
name=David&age=25
```

**append()**

Adds a new parameter value without removing existing values.

```javascript
const params = new URLSearchParams();

params.append("tag", "node");
params.append("tag", "backend");

console.log(params.toString());
```

Output:

```text
tag=node&tag=backend
```

**delete()**

Removes a parameter.

```javascript
const params = new URLSearchParams("name=John&age=25");

params.delete("age");

console.log(params.toString());
```

Output:

```text
name=John
```

**has()**

Checks whether a parameter exists.

```javascript
const params = new URLSearchParams("name=John&age=25");

console.log(params.has("name"));
console.log(params.has("email"));
```

Output:

```text
true
false
```

**toString()**

Returns the serialized query string without a leading `?`.

```javascript
const params = new URLSearchParams({
  page: "2",
  limit: "10",
});

console.log(params.toString());
```

Output:

```text
page=2&limit=10
```

**sort()**

Sorts parameters by their keys using a stable sorting algorithm.

```javascript
const params = new URLSearchParams(
  "z=10&a=20&m=30"
);

params.sort();

console.log(params.toString());
```

Output:

```text
a=20&m=30&z=10
```

# 🗁 Iterating URL Parameters

`URLSearchParams` supports iteration.

Example:

```javascript
const params = new URLSearchParams(
  "name=John&age=25&city=London"
);

for (const [key, value] of params) {
  console.log(`${key}: ${value}`);
}
```

Output:

```text
name: John
age: 25
city: London
```

You can also use:

* `keys()` — Iterates over parameter names.
* `values()` — Iterates over parameter values.
* `entries()` — Iterates over key-value pairs.
* `forEach()` — Executes a callback for each parameter.

Example:

```javascript
const params = new URLSearchParams(
  "name=John&age=25"
);

params.forEach((value, key) => {
  console.log(key, value);
});
```

# 🗁 URLSearchParams with URL Objects

The `searchParams` property provides direct access to a URL's query parameters.

Example:

```javascript
const url = new URL(
  "https://example.com/products?page=1&limit=10"
);

console.log(url.searchParams.get("page"));
console.log(url.searchParams.get("limit"));
```

Output:

```text
1
10
```

**Modifying Query Parameters**

```javascript
const url = new URL("https://example.com/products");

url.searchParams.set("page", "2");
url.searchParams.set("limit", "20");
url.searchParams.append("category", "electronics");

console.log(url.href);
```

Output:

```text
https://example.com/products?page=2&limit=20&category=electronics
```

Changes made through `searchParams` update the URL object.

# 🗁 URL Encoding and Decoding

URLs have rules governing which characters can appear in different components.

Special characters may need encoding before being included in a URL.

`encodeURIComponent()` encodes a value so it can be safely used as an individual URL component.

Example:

```javascript
const search = "Node.js & Backend Development";

const encoded = encodeURIComponent(search);

console.log(encoded);
```

Output:

```text
Node.js%20%26%20Backend%20Development
```

**Decoding**

Use `decodeURIComponent()` to decode an encoded component.

```javascript
const encoded = "Node.js%20%26%20Backend%20Development";

const decoded = decodeURIComponent(encoded);

console.log(decoded);
```

Output:

```text
Node.js & Backend Development
```

**encodeURI() vs encodeURIComponent()**

| Function | Purpose |
| --- | --- |
| `encodeURI()` | Encodes a complete URI while preserving certain structural characters |
| `encodeURIComponent()` | Encodes an individual URI component more aggressively |
| `decodeURI()` | Decodes a complete URI |
| `decodeURIComponent()` | Decodes an individual URI component |

Example:

```javascript
const fullUrl = "https://example.com/search?q=Node.js";

console.log(encodeURI(fullUrl));

console.log(encodeURIComponent("Node.js & Backend"));
```

Use `URL` and `URLSearchParams` for structured URL construction whenever possible instead of manually encoding and concatenating query strings.

# 🗁 Converting URL Objects to Strings

A URL object can be converted into its serialized string representation.

Example:

```javascript
const url = new URL("https://example.com/users");

console.log(url.href);
console.log(url.toString());
```

Both return:

```text
https://example.com/users
```

The `href` property and `toString()` method are commonly used when passing URLs to APIs that expect strings.

# 🗁 fileURLToPath()

The `fileURLToPath()` method converts a `file:` URL into a platform-specific filesystem path.

This is particularly useful in ES Modules because `import.meta.url` returns a URL.

Example:

```javascript
import { fileURLToPath } from "node:url";

const filePath = fileURLToPath(import.meta.url);

console.log(filePath);
```

Possible Linux output:

```text
/home/user/project/index.js
```

**Using It with path.dirname()**

```javascript
import path from "node:path";
import { fileURLToPath } from "node:url";

const __filename = fileURLToPath(import.meta.url);

const __dirname = path.dirname(__filename);

console.log(__dirname);
```

This provides the equivalent of CommonJS `__dirname` in an ES Module.

`fileURLToPath()` correctly handles URL encoding and platform-specific filesystem path conventions.

Avoid manually replacing `file://` or decoding URL strings to construct filesystem paths.

# 🗁 pathToFileURL()

The `pathToFileURL()` method converts a filesystem path into a `file:` URL.

Example:

```javascript
import { pathToFileURL } from "node:url";

const fileUrl = pathToFileURL("/home/user/project/index.js");

console.log(fileUrl.href);
```

Output:

```text
file:///home/user/project/index.js
```

This method correctly handles special characters in filesystem paths.

**Using a Dynamic Path**

```javascript
import path from "node:path";
import { pathToFileURL } from "node:url";

const filePath = path.resolve("data", "users.json");

const fileUrl = pathToFileURL(filePath);

console.log(fileUrl.href);
```

This is useful when APIs expect file URLs instead of ordinary filesystem paths.

# 🗁 URL Module with HTTP Requests

The URL module is commonly used when processing incoming HTTP requests.

Example:

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  const url = new URL(
    request.url,
    `http://${request.headers.host}`
  );

  console.log("Path:", url.pathname);

  console.log("Search:", url.searchParams.get("search"));

  response.writeHead(200, {
    "Content-Type": "application/json",
  });

  response.end(
    JSON.stringify({
      path: url.pathname,
      search: url.searchParams.get("search"),
    })
  );
});

server.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

Test:

```bash
curl "http://localhost:3000/products?search=phone"
```

Possible response:

```json
{
  "path": "/products",
  "search": "phone"
}
```

In production applications, validate the request target and avoid blindly trusting the incoming `Host` header when constructing absolute URLs. Use a configured trusted origin or a framework-provided request URL mechanism where appropriate.

# 🗁 Building Dynamic URLs

You can construct URLs dynamically using `URL` and `URLSearchParams`.

Example:

```javascript
const url = new URL("https://api.example.com/products");

url.searchParams.set("page", "1");
url.searchParams.set("limit", "20");
url.searchParams.set("category", "electronics");

console.log(url.href);
```

Output:

```text
https://api.example.com/products?page=1&limit=20&category=electronics
```

This is useful for API clients, search interfaces, pagination, and filtering systems.

# 🗁 URL Validation

The `URL` constructor can be used to validate whether a string can be parsed as a URL.

Example:

```javascript
function isValidUrl(value) {
  try {
    new URL(value);

    return true;
  } catch {
    return false;
  }
}

console.log(isValidUrl("https://example.com"));
console.log(isValidUrl("not-a-valid-url"));
```

Output:

```text
true
false
```

The constructor requires an absolute URL unless a valid base URL is provided.

**Validating HTTP and HTTPS Protocols**

A successfully parsed URL is not necessarily an acceptable destination for an application.

You may also need to validate the protocol and hostname.

```javascript
function validateHttpUrl(value) {
  try {
    const url = new URL(value);

    return (
      url.protocol === "http:" ||
      url.protocol === "https:"
    );
  } catch {
    return false;
  }
}

console.log(validateHttpUrl("https://example.com"));
console.log(validateHttpUrl("javascript:alert(1)"));
```

Output:

```text
true
false
```

For applications that fetch user-provided URLs, protocol validation alone is insufficient. Apply destination restrictions and network-level protections appropriate to the application.

# 🗁 Common Mistakes

**Manually Splitting URL Strings**

Avoid manually extracting query parameters or path components using string methods.

Use the URL API instead.

**Confusing pathname and search**

`pathname` contains the resource path, while `search` contains the query string.

**Forgetting the Base URL**

Relative URLs require a base URL when constructing a `URL` object.

**Using encodeURI() for Query Values**

Use `encodeURIComponent()` for individual values, or preferably use `URLSearchParams`.

**Manually Converting File URLs**

Do not manually remove `file://` or decode URL strings to obtain filesystem paths.

Use `fileURLToPath()`.

**Assuming Every Valid URL Is Safe**

A parseable URL may still use an undesirable protocol or point to an untrusted destination.

Validate URLs according to the application's security requirements.

**Trusting Incoming Host Headers**

Avoid using untrusted request headers to generate security-sensitive absolute URLs without validation.

# 🗁 Best Practices

* Prefer the WHATWG `URL` API for URL parsing and construction.
* Use `URLSearchParams` for query parameter management.
* Avoid manually concatenating query strings.
* Use `encodeURIComponent()` when encoding individual components manually.
* Use `fileURLToPath()` for converting file URLs into filesystem paths.
* Use `pathToFileURL()` for converting filesystem paths into file URLs.
* Validate protocols and destinations when accepting external URLs.
* Avoid embedding credentials in URLs.
* Do not expose sensitive information through query parameters.
* Validate incoming request parameters before using them.
* Use trusted origins when generating absolute URLs in backend applications.

# 🗁 Practical Exercises

* Create a URL object from an absolute URL.
* Extract the protocol, hostname, port, pathname, and origin.
* Modify the hostname and pathname.
* Resolve a relative URL using a base URL.
* Create query parameters using `URLSearchParams`.
* Retrieve a query parameter using `get()`.
* Retrieve repeated parameters using `getAll()`.
* Add parameters using `append()`.
* Update parameters using `set()`.
* Remove parameters using `delete()`.
* Iterate over URL parameters.
* Encode and decode URL components.
* Convert a URL object into a string.
* Convert `import.meta.url` into a filesystem path.
* Convert a filesystem path into a file URL.
* Build a dynamic API URL with pagination and filtering.
* Create a small HTTP server that reads query parameters.
* Validate URLs and restrict accepted protocols.
* Build a utility that extracts URL components.
* Implement a safe URL construction function for an API client.

# 🗁 Key Takeaways

* The URL module provides utilities for parsing and manipulating URLs.
* Import its functions using `node:url`.
* The WHATWG `URL` API is available globally in Node.js.
* The `URL` constructor creates structured URL objects.
* URL properties expose protocol, hostname, pathname, query, and other components.
* `URLSearchParams` simplifies query parameter management.
* `encodeURIComponent()` encodes individual URL components.
* `fileURLToPath()` converts file URLs into filesystem paths.
* `pathToFileURL()` converts filesystem paths into file URLs.
* URL objects are useful when processing HTTP requests and constructing API endpoints.
* URL parsing does not replace application-specific validation and security checks.
