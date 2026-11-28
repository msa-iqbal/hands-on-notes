# URL API

The **URL API** is a browser-provided JavaScript API for creating, parsing, inspecting, modifying, and serializing URLs.

It provides the `URL` interface, which represents a URL as a structured object rather than an ordinary string.

Instead of manually manipulating URL strings, you can use properties such as `hostname`, `pathname`, `search`, and `hash`.

The URL API is useful for:

* Parsing absolute and relative URLs.
* Reading URL components.
* Building URLs dynamically.
* Resolving relative URLs against a base URL.
* Modifying URL components safely.
* Creating temporary URLs for `Blob` and other binary data.
* Validating URL structure before using a URL.

# 🗁 URL Structure

A typical URL has the following structure:

```text
https://username:password@example.com:8080/products/items?id=25&sort=price#details
```

Its components are:

| Component | Value | Description |
| --- | --- | --- |
| Protocol | `https:` | Communication scheme |
| Username | `username` | Optional authentication username |
| Password | `password` | Optional authentication password |
| Hostname | `example.com` | Domain or host |
| Port | `8080` | Optional port number |
| Host | `example.com:8080` | Hostname and port |
| Origin | `https://example.com:8080` | Scheme, hostname, and port |
| Pathname | `/products/items` | Resource path |
| Search | `?id=25&sort=price` | Query string |
| Hash | `#details` | Fragment identifier |
| Href | Full URL | Serialized URL |

# 🗁 Creating URL Objects

Use the `URL` constructor to create a URL object.

```javascript
const url = new URL("https://example.com/products");

console.log(url);
```

The constructor accepts an absolute URL.

```javascript
const url = new URL("https://example.com/products");

console.log(url.href);
// https://example.com/products
```

A URL object can also be created from a relative URL when a base URL is provided.

```javascript
const url = new URL(
    "/products",
    "https://example.com"
);

console.log(url.href);
// https://example.com/products
```

Without a base URL, a relative URL generally causes a `TypeError`.

```javascript
const url = new URL("/products");

// TypeError: Invalid URL
```

# 🗁 Resolving Relative URLs

The second argument of the `URL` constructor provides the base URL used to resolve relative references.

```javascript
const base = "https://example.com/products/";

const absolute = new URL("details", base);

console.log(absolute.href);
// https://example.com/products/details
```

Different relative references resolve differently.

```javascript
const base = "https://example.com/products/items.html";

console.log(new URL("details", base).href);
// https://example.com/products/details

console.log(new URL("../categories", base).href);
// https://example.com/categories

console.log(new URL("/about", base).href);
// https://example.com/about

console.log(new URL("?page=2", base).href);
// https://example.com/products/items.html?page=2

console.log(new URL("#description", base).href);
// https://example.com/products/items.html#description
```

The base URL is treated as a URL, not simply as a directory string. Its trailing slash and final path segment affect relative resolution.

# 🗁 URL Properties

The `URL` object exposes properties for accessing and modifying URL components.

```javascript
const url = new URL(
    "https://example.com:8080/products?id=25#details"
);

console.log(url.href);
console.log(url.origin);
console.log(url.protocol);
console.log(url.username);
console.log(url.password);
console.log(url.host);
console.log(url.hostname);
console.log(url.port);
console.log(url.pathname);
console.log(url.search);
console.log(url.hash);
```

Important properties:

| Property | Description |
| --- | --- |
| `href` | Complete serialized URL |
| `origin` | Scheme, hostname, and effective port |
| `protocol` | URL scheme, including the colon |
| `username` | Username component |
| `password` | Password component |
| `host` | Hostname and port |
| `hostname` | Hostname without port |
| `port` | Explicit port, or an empty string |
| `pathname` | Path component |
| `search` | Query string, including `?` |
| `hash` | Fragment, including `#` |

# 🗁 Reading URL Components

You can inspect individual components without manually splitting a URL string.

```javascript
const url = new URL(
    "https://example.com/products?id=25#details"
);

const protocol = url.protocol;
const hostname = url.hostname;
const pathname = url.pathname;
const query = url.search;
const fragment = url.hash;

console.log(protocol);
// https:

console.log(hostname);
// example.com

console.log(pathname);
// /products

console.log(query);
// ?id=25

console.log(fragment);
// #details
```

This is more reliable than using string operations because the browser parses the URL according to URL parsing rules.

# 🗁 Modifying URL Components

URL properties can be assigned new values.

```javascript
const url = new URL("https://example.com/products");

url.pathname = "/articles";
url.search = "?category=technology";
url.hash = "#latest";

console.log(url.href);
// https://example.com/articles?category=technology#latest
```

You can also modify the hostname, protocol, and port.

```javascript
const url = new URL("https://example.com/products");

url.hostname = "api.example.com";
url.protocol = "http:";
url.port = "8080";

console.log(url.href);
// http://api.example.com:8080/products
```

The `href` property can replace the entire URL.

```javascript
const url = new URL("https://example.com");

url.href = "https://developer.example.com/docs";

console.log(url.href);
```

Invalid assignments may throw an error or be ignored depending on the property and parsing rules. Do not assume every assignment succeeds.

# 🗁 Working with the Current Page URL

The browser exposes the current page URL through `window.location`.

```javascript
console.log(window.location.href);
console.log(window.location.origin);
console.log(window.location.protocol);
console.log(window.location.hostname);
console.log(window.location.pathname);
console.log(window.location.search);
console.log(window.location.hash);
```

You can create a URL object from the current location.

```javascript
const currentUrl = new URL(window.location.href);

console.log(currentUrl.pathname);
console.log(currentUrl.search);
```

You can modify the current URL using the History API or navigate using location methods.

```javascript
const url = new URL(window.location.href);

url.search = "?page=2";

window.history.pushState({}, "", url);
```

This updates the browser's address bar without performing a full page navigation.

To navigate to another URL:

```javascript
window.location.assign("https://example.com/about");
```

To replace the current history entry:

```javascript
window.location.replace("https://example.com/login");
```

# 🗁 Using document.baseURI

The `document.baseURI` property returns the document's base URL.

It normally corresponds to the document URL, but an HTML `<base>` element can change how relative URLs are resolved.

```html
<base href="https://example.com/docs/">
```

```javascript
console.log(document.baseURI);
// https://example.com/docs/

const url = new URL("installation", document.baseURI);

console.log(url.href);
// https://example.com/docs/installation
```

This is useful when resolving relative URLs according to the document's configured base.

# 🗁 URL Serialization

A URL object can be converted back into a string using `href` or `toString()`.

```javascript
const url = new URL("https://example.com/products");

console.log(url.href);
console.log(url.toString());
```

Both produce the serialized URL.

You can also use template literals or string conversion when a URL object is expected to become a string.

```javascript
const url = new URL("https://example.com/products");

const endpoint = `${url}/details`;

console.log(endpoint);
```

URL serialization may normalize certain components, including hostnames, default ports, and path segments.

For example:

```javascript
const url = new URL("HTTPS://EXAMPLE.COM:443/products");

console.log(url.href);
// https://example.com/products
```

The default HTTPS port `443` is omitted during serialization.

# 🗁 Percent Encoding

URLs cannot contain every character directly in every component.

The URL API automatically handles percent encoding where required.

```javascript
const url = new URL("https://example.com");

url.pathname = "/products/my product";

console.log(url.href);
// https://example.com/products/my%20product
```

Some characters are represented using percent-encoded sequences.

```text
Space       %20
#           %23
?           %3F
%           %25
```

The exact encoding depends on the URL component and its encoding rules.

Avoid applying `encodeURIComponent()` to an entire URL. It is intended for individual URL components, not complete URLs.

# 🗁 URL Parsing Errors

The `URL` constructor throws a `TypeError` when it cannot parse the supplied input as a valid URL.

Use `try...catch` to handle invalid URLs.

```javascript
function parseUrl(value) {
    try {
        return new URL(value);
    } catch (error) {
        console.error("Invalid URL:", error.message);

        return null;
    }
}

const validUrl = parseUrl("https://example.com");
const invalidUrl = parseUrl("not-a-valid-url");

console.log(validUrl);
console.log(invalidUrl);
```

When parsing relative URLs, provide a base URL.

```javascript
const url = new URL(
    "/products",
    "https://example.com"
);
```

# 🗁 URL.canParse()

`URL.canParse()` checks whether a string can be parsed as a URL.

It returns a boolean instead of throwing an exception.

```javascript
console.log(
    URL.canParse("https://example.com")
);
// true

console.log(
    URL.canParse("invalid-url")
);
// false
```

For relative URLs, provide a base URL.

```javascript
console.log(
    URL.canParse("/products", "https://example.com")
);
// true
```

This method is useful when you only need to check whether parsing is possible.

# 🗁 URL.parse()

`URL.parse()` attempts to parse a URL and returns a `URL` object when successful.

If parsing fails, it returns `null` instead of throwing a `TypeError`.

```javascript
const url = URL.parse("https://example.com/products");

console.log(url);
```

Invalid input:

```javascript
const url = URL.parse("invalid-url");

console.log(url);
// null
```

It also accepts a base URL for resolving relative references.

```javascript
const url = URL.parse(
    "/products",
    "https://example.com"
);

console.log(url.href);
// https://example.com/products
```

`URL.parse()` and `URL.canParse()` are newer additions to the URL API. Check browser compatibility before relying on them in applications targeting older browsers.

The constructor with `try...catch` remains a useful compatibility fallback.

```javascript
function safeParseUrl(value, base) {
    try {
        return base
            ? new URL(value, base)
            : new URL(value);
    } catch {
        return null;
    }
}
```

# 🗁 URL.createObjectURL()

`URL.createObjectURL()` creates a temporary URL representing a `Blob` or `MediaSource` object.

This is commonly used to display locally generated or selected files without uploading them to a server first.

```javascript
const blob = new Blob(
    ["Hello, World!"],
    { type: "text/plain" }
);

const objectUrl = URL.createObjectURL(blob);

console.log(objectUrl);
// blob:https://example.com/...
```

The returned URL can be assigned to supported resource properties.

For example, displaying an image selected by the user:

```html
<input type="file" id="imageInput" accept="image/*">

<img id="preview" alt="Image preview">
```

```javascript
const input = document.querySelector("#imageInput");
const preview = document.querySelector("#preview");

input.addEventListener("change", () => {
    const file = input.files[0];

    if (!file) return;

    const objectUrl = URL.createObjectURL(file);

    preview.src = objectUrl;
});
```

The object URL references the selected file locally.

# 🗁 URL.revokeObjectURL()

Object URLs should be released when they are no longer needed.

Use `URL.revokeObjectURL()` to release the browser's reference to an object URL.

```javascript
const blob = new Blob(
    ["Temporary content"],
    { type: "text/plain" }
);

const objectUrl = URL.createObjectURL(blob);

// Use the object URL.

URL.revokeObjectURL(objectUrl);
```

For image previews, revoke the previous URL when replacing it.

```javascript
let currentObjectUrl = null;

input.addEventListener("change", () => {
    const file = input.files[0];

    if (!file) return;

    if (currentObjectUrl) {
        URL.revokeObjectURL(currentObjectUrl);
    }

    currentObjectUrl = URL.createObjectURL(file);

    preview.src = currentObjectUrl;
});
```

For media resources, revoke the URL after it is no longer required. Do not revoke it immediately if the browser still needs to load or display the resource.

# 🗁 Practical Example: Building an API URL

The URL API makes it easier to construct API endpoints dynamically.

```javascript
const apiUrl = new URL(
    "/api/products",
    "https://example.com"
);

apiUrl.search = "?category=books";

console.log(apiUrl.href);
// https://example.com/api/products?category=books
```

For more advanced query-string manipulation, use the `URLSearchParams` API, covered in the next document.

# 🗁 Practical Example: Validating an External URL

When accepting a URL from user input, parsing it is only the first step.

You should also validate the allowed protocol and, when appropriate, the hostname.

```javascript
function isAllowedUrl(value) {
    try {
        const url = new URL(value);

        const allowedProtocols = [
            "https:"
        ];

        const allowedHosts = [
            "example.com",
            "www.example.com"
        ];

        return (
            allowedProtocols.includes(url.protocol) &&
            allowedHosts.includes(url.hostname)
        );
    } catch {
        return false;
    }
}

console.log(
    isAllowedUrl("https://example.com")
);
// true

console.log(
    isAllowedUrl("javascript:alert(1)")
);
// false

console.log(
    isAllowedUrl("https://malicious.example")
);
// false
```

Important considerations:

* Prefer HTTPS for external links.
* Validate the protocol instead of trusting the input.
* Use hostname allowlists when only specific destinations are permitted.
* Avoid trusting URLs merely because the `URL` constructor accepts them.
* URL parsing does not sanitize HTML or prevent every form of injection.
* When using user-controlled URLs in redirects, validate the destination against an explicit policy.

# 🗁 Same-Origin Considerations

A URL's origin consists of its scheme, hostname, and effective port.

```javascript
const first = new URL("https://example.com/products");
const second = new URL("https://example.com/articles");

console.log(first.origin === second.origin);
// true
```

Different schemes produce different origins.

```javascript
const first = new URL("http://example.com");
const second = new URL("https://example.com");

console.log(first.origin === second.origin);
// false
```

Different ports also produce different origins.

```javascript
const first = new URL("https://example.com:8080");
const second = new URL("https://example.com:3000");

console.log(first.origin === second.origin);
// false
```

The same-origin policy is an important browser security mechanism that restricts how documents and scripts from different origins interact.

# 🗁 URL API Best Practices

* Use the `URL` constructor instead of manually splitting URL strings.
* Provide a base URL when resolving relative references.
* Use `window.location` when working with the current page URL.
* Use `document.baseURI` when relative URL resolution should respect the document's base.
* Use `URL.canParse()` or `try...catch` to handle parsing failures.
* Validate protocols and hostnames for user-controlled URLs.
* Do not confuse URL parsing with security sanitization.
* Use `URLSearchParams` for query-string manipulation.
* Release object URLs with `URL.revokeObjectURL()` when they are no longer needed.
* Check browser compatibility before relying on newer URL API methods.

# 🗁 Summary

The URL API provides a structured and reliable way to work with URLs in JavaScript.

Its main capabilities include:

* Creating and parsing URL objects.
* Reading and modifying URL components.
* Resolving relative URLs.
* Serializing URLs.
* Checking URL validity.
* Creating and releasing temporary object URLs.
* Inspecting URL origins for security-related logic.

The `URL` interface is particularly useful when building browser applications that interact with APIs, handle user-provided links, manage navigation, or work with local files.
