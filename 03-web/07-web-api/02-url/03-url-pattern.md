# URL Pattern API

The **URL Pattern API** provides a standardized way to match URLs against patterns.

It allows JavaScript applications to identify URLs based on their:

* Protocol
* Hostname
* Port
* Pathname
* Query parameters
* Fragment identifiers

Instead of manually extracting URL components and comparing strings, you can define a pattern and test whether a URL matches it.

The API is useful for:

* Client-side routing.
* Matching application routes.
* Identifying URL structures.
* Handling dynamic route parameters.
* Building lightweight URL-based dispatching systems.
* Matching specific URL components.

# 🗁 Understanding URL Patterns

Consider the following URLs:

```text
https://example.com/users
https://example.com/users/123
https://example.com/products/45
https://example.com/articles/javascript
```

You might want to match all URLs that follow this structure:

```text
https://example.com/users/:id
```

Here, `:id` represents a dynamic path parameter.

The URL Pattern API supports this kind of matching directly.

# 🗁 Browser Compatibility

The URL Pattern API is a relatively modern browser feature.

It is available in modern browsers, but support varies by browser and version. Check compatibility before using it in applications that target older browsers.

You can detect support at runtime:

```javascript
if ("URLPattern" in globalThis) {
    console.log("URL Pattern API is supported");
} else {
    console.log("URL Pattern API is not supported");
}
```

When unsupported, use a routing library or an alternative matching implementation.

# 🗁 Creating a URLPattern

Create a pattern using the `URLPattern` constructor.

```javascript
const pattern = new URLPattern({
    pathname: "/users/:id"
});
```

This pattern matches paths containing a user identifier.

```javascript
console.log(
    pattern.test("https://example.com/users/123")
);
// true

console.log(
    pattern.test("https://example.com/products/123")
);
// false
```

The pattern only specifies the pathname, so it can match the same path on different origins.

# 🗁 Matching Complete URLs

You can define patterns for multiple URL components.

```javascript
const pattern = new URLPattern({
    protocol: "https",
    hostname: "example.com",
    pathname: "/users/:id"
});
```

Test URLs against the pattern:

```javascript
console.log(
    pattern.test("https://example.com/users/123")
);
// true

console.log(
    pattern.test("http://example.com/users/123")
);
// false

console.log(
    pattern.test("https://other.com/users/123")
);
// false
```

This allows you to match specific URL structures rather than relying on pathname alone.

# 🗁 Using String Patterns

The constructor also accepts a URL pattern string.

```javascript
const pattern = new URLPattern(
    "https://example.com/users/:id"
);

console.log(
    pattern.test("https://example.com/users/123")
);
// true
```

You can use wildcards and named parameters.

```javascript
const pattern = new URLPattern(
    "https://example.com/*"
);
```

This matches paths under the specified origin.

# 🗁 Dynamic Path Parameters

Named parameters allow you to match variable sections of a URL.

```javascript
const pattern = new URLPattern({
    pathname: "/users/:id"
});
```

Examples:

```javascript
console.log(
    pattern.test("https://example.com/users/1")
);
// true

console.log(
    pattern.test("https://example.com/users/25")
);
// true

console.log(
    pattern.test("https://example.com/users/john")
);
// true
```

The parameter matches a path segment.

You can define multiple named parameters.

```javascript
const pattern = new URLPattern({
    pathname: "/users/:userId/posts/:postId"
});

console.log(
    pattern.test(
        "https://example.com/users/10/posts/25"
    )
);
// true
```

Here:

* `userId` represents the user identifier.
* `postId` represents the post identifier.

# 🗁 Extracting Matched Parameters

Use `exec()` to retrieve details about a successful match.

```javascript
const pattern = new URLPattern({
    pathname: "/users/:id"
});

const result = pattern.exec(
    "https://example.com/users/123"
);

console.log(result);
```

The returned result contains information about the matched URL components.

Access the named pathname parameter:

```javascript
console.log(result.pathname.groups.id);
// 123
```

You can also inspect the matched input and other URL components.

```javascript
console.log(result.pathname.input);
console.log(result.pathname.groups);
```

If the URL does not match, `exec()` returns `null`.

```javascript
const result = pattern.exec(
    "https://example.com/products/123"
);

console.log(result);
// null
```

Always check the result before accessing its properties.

```javascript
const result = pattern.exec(
    "https://example.com/users/123"
);

if (result) {
    console.log(result.pathname.groups.id);
}
```

# 🗁 Using Wildcards

The `*` wildcard matches arbitrary content within a URL component.

```javascript
const pattern = new URLPattern({
    pathname: "/files/*"
});
```

Examples:

```javascript
console.log(
    pattern.test("https://example.com/files/image.png")
);
// true

console.log(
    pattern.test("https://example.com/files/documents/report.pdf")
);
// true

console.log(
    pattern.test("https://example.com/images/photo.png")
);
// false
```

Wildcards are useful for matching broad route structures.

# 🗁 Optional Parameters

URL patterns support optional portions of a pattern.

For example, a route may contain an optional trailing segment.

```javascript
const pattern = new URLPattern({
    pathname: "/users/:id?"
});
```

The optional parameter allows the corresponding segment to be absent.

```javascript
console.log(
    pattern.test("https://example.com/users")
);
// true

console.log(
    pattern.test("https://example.com/users/123")
);
// true
```

Optional syntax follows the URL Pattern API's pattern grammar. Test complex patterns against the browsers you intend to support.

# 🗁 Matching Query Parameters

You can define patterns for the search component.

```javascript
const pattern = new URLPattern({
    pathname: "/products",
    search: "category=books"
});
```

Test matching URLs:

```javascript
console.log(
    pattern.test(
        "https://example.com/products?category=books"
    )
);
// true

console.log(
    pattern.test(
        "https://example.com/products?category=electronics"
    )
);
// false
```

You can also use named groups in query patterns.

```javascript
const pattern = new URLPattern({
    pathname: "/products",
    search: "category=:category"
});

const result = pattern.exec(
    "https://example.com/products?category=books"
);

console.log(result.search.groups.category);
// books
```

For more advanced query-string manipulation, use `URLSearchParams`.

# 🗁 Matching Hash Fragments

You can match the fragment identifier using the `hash` component.

```javascript
const pattern = new URLPattern({
    pathname: "/articles",
    hash: "comments"
});
```

Example:

```javascript
console.log(
    pattern.test(
        "https://example.com/articles#comments"
    )
);
// true
```

A named parameter can capture a fragment value.

```javascript
const pattern = new URLPattern({
    pathname: "/articles",
    hash: ":section"
});

const result = pattern.exec(
    "https://example.com/articles#comments"
);

console.log(result.hash.groups.section);
// comments
```

# 🗁 Matching Different URL Components

A URLPattern can combine several components into one matching rule.

```javascript
const pattern = new URLPattern({
    protocol: "https",
    hostname: "example.com",
    pathname: "/api/users/:id",
    search: "active=true",
    hash: "*"
});
```

This pattern checks:

* HTTPS protocol.
* `example.com` hostname.
* A user identifier in the pathname.
* An `active=true` query string.
* Any matching fragment.

```javascript
const matches = pattern.test(
    "https://example.com/api/users/123?active=true#profile"
);

console.log(matches);
// true
```

# 🗁 Case Sensitivity

URL Pattern matching is generally case-insensitive for components such as protocol and hostname.

Pathname matching is case-sensitive by default.

```javascript
const pattern = new URLPattern({
    pathname: "/Users/:id"
});

console.log(
    pattern.test("https://example.com/Users/123")
);
// true

console.log(
    pattern.test("https://example.com/users/123")
);
// false
```

You can configure case-insensitive matching using the `ignoreCase` option.

```javascript
const pattern = new URLPattern(
    {
        pathname: "/Users/:id"
    },
    {
        ignoreCase: true
    }
);

console.log(
    pattern.test("https://example.com/users/123")
);
// true
```

# 🗁 Using Base URLs

URLPattern supports relative patterns when a base URL is provided.

```javascript
const pattern = new URLPattern(
    "/users/:id",
    "https://example.com"
);
```

Test the resulting pattern:

```javascript
console.log(
    pattern.test("https://example.com/users/123")
);
// true
```

The base URL provides the origin and other URL context needed to resolve the pattern.

# 🗁 Practical Example: Simple Route Matching

URLPattern can be used to build a basic route dispatcher.

```javascript
const routes = [
    {
        pattern: new URLPattern({
            pathname: "/"
        }),
        handler: () => "Home Page"
    },
    {
        pattern: new URLPattern({
            pathname: "/users/:id"
        }),
        handler: (result) =>
            `User ID: ${result.pathname.groups.id}`
    },
    {
        pattern: new URLPattern({
            pathname: "/products/:id"
        }),
        handler: (result) =>
            `Product ID: ${result.pathname.groups.id}`
    }
];

function resolveRoute(input) {
    for (const route of routes) {
        const result = route.pattern.exec(input);

        if (result) {
            return route.handler(result);
        }
    }

    return "404 - Page Not Found";
}

console.log(
    resolveRoute("https://example.com/")
);
// Home Page

console.log(
    resolveRoute("https://example.com/users/42")
);
// User ID: 42

console.log(
    resolveRoute("https://example.com/products/15")
);
// Product ID: 15

console.log(
    resolveRoute("https://example.com/about")
);
// 404 - Page Not Found
```

This demonstrates how URLPattern can support basic routing without manually extracting path segments.

For production applications, a dedicated routing library may provide additional functionality such as nested routes, navigation guards, lazy loading, and route lifecycle management.

# 🗁 URLPattern vs URL vs URLSearchParams

These APIs solve different problems.

| API | Primary Purpose |
| --- | --- |
| `URL` | Parse, construct, and modify complete URLs |
| `URLSearchParams` | Read and modify query parameters |
| `URLPattern` | Match URLs against defined patterns |

Example:

```javascript
const url = new URL(
    "https://example.com/users/123?active=true"
);

const params = url.searchParams;

const pattern = new URLPattern({
    pathname: "/users/:id"
});

console.log(url.pathname);
// /users/123

console.log(params.get("active"));
// true

console.log(pattern.test(url.href));
// true
```

These APIs complement each other when building browser applications.

# 🗁 Error Handling

Invalid pattern syntax can cause the `URLPattern` constructor to throw a `TypeError`.

Use `try...catch` when patterns are created dynamically.

```javascript
function createPattern(input) {
    try {
        return new URLPattern(input);
    } catch (error) {
        console.error(
            "Invalid URL pattern:",
            error.message
        );

        return null;
    }
}

const pattern = createPattern({
    pathname: "/users/:id"
});
```

Also remember:

* `test()` returns a boolean.
* `exec()` returns a match result or `null`.
* A syntactically valid pattern does not guarantee that a particular URL will match.
* Validate dynamic pattern definitions when they come from external input.

# 🗁 URL Pattern API Best Practices

* Use URLPattern when matching structured URL routes.
* Use named parameters for dynamic path segments.
* Use `test()` when you only need a boolean result.
* Use `exec()` when you need extracted parameter values.
* Use component-specific patterns when matching only part of a URL.
* Check browser support before relying on the API.
* Handle invalid patterns with `try...catch`.
* Validate extracted values before using them in application logic.
* Prefer established routing libraries for complex application routing.
* Do not treat URL matching as a replacement for authorization or input validation.

# 🗁 Summary

The URL Pattern API provides a declarative way to match URLs using structured patterns.

Its primary capabilities include:

* Matching URL components.
* Defining dynamic path parameters.
* Using wildcards and optional segments.
* Matching query strings and fragments.
* Extracting named parameters with `exec()`.
* Checking matches with `test()`.
* Building lightweight URL-based routing systems.

Together with `URL` and `URLSearchParams`, URLPattern provides a useful foundation for working with URLs in modern browser applications.
