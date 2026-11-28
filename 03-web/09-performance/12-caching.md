# Caching

Caching is the process of storing copies of previously retrieved or generated data so that future requests can access that data more efficiently.

In web development, caching reduces unnecessary network requests, server processing, and resource loading time.

When a browser requests a resource, it may retrieve the resource from:

* Browser memory cache.
* Browser disk cache.
* Service Worker Cache Storage.
* A CDN cache.
* A reverse proxy cache.
* An application-level cache.
* The origin server.

A well-designed caching strategy improves performance, reduces bandwidth consumption, and decreases server workload.

# 🗁 Why Caching Matters

Without caching, browsers may repeatedly download the same resources.

For example, consider a website with the following assets:

```text
index.html
styles.css
app.js
logo.webp
fonts.woff2
```

If every page visit downloads all these resources again, unnecessary network traffic is generated.

With caching, reusable resources can be retrieved from local or intermediary storage.

Benefits include:

* Faster page loading.
* Reduced network requests.
* Lower bandwidth consumption.
* Reduced server workload.
* Better application responsiveness.
* Improved scalability.
* Better performance on slow networks.

# 🗁 How Browser Caching Works

A typical browser caching process:

```text
Browser Requests Resource
          |
          v
Check Available Cache
          |
     +----+----+
     |         |
   Cached    Missing
     |         |
     v         v
Use Cache   Request Server
               |
               v
         Receive Response
               |
               v
         Store if Cacheable
               |
               v
           Use Resource
```

The exact behavior depends on HTTP caching directives, validators, request headers, and browser cache state.

# 🗁 Types of Browser Caches

Browsers use several caching mechanisms.

**Memory Cache**

Memory cache stores resources in the browser's memory.

Characteristics:

* Very fast access.
* Usually temporary.
* Resources may disappear when memory is reclaimed or the browser session changes.
* Often useful for resources reused during page navigation.

**Disk Cache**

Disk cache stores resources on local storage.

Characteristics:

* Can survive page reloads.
* May persist across browser sessions.
* Useful for larger or reusable resources.
* Subject to browser cache limits and eviction policies.

**HTTP Cache**

HTTP caching is the standardized mechanism for storing and reusing HTTP responses.

It uses response headers such as:

* `Cache-Control`.
* `Expires`.
* `ETag`.
* `Last-Modified`.
* `Vary`.

**Cache Storage**

Cache Storage is an API that allows applications and Service Workers to store request and response pairs explicitly.

It is commonly used for offline support and custom caching strategies.

# 🗁 HTTP Caching

HTTP caching allows browsers and intermediary caches to store HTTP responses according to server-provided caching policies.

Example response:

```http
HTTP/1.1 200 OK
Content-Type: text/css
Cache-Control: public, max-age=3600

body {
  font-family: sans-serif;
}
```

This response can be considered fresh for 3600 seconds, subject to the caching rules.

When the browser requests the resource again during that period, it can reuse the cached response without contacting the origin server.

# 🗁 Cache-Control Header

`Cache-Control` is the primary HTTP header used to define caching behavior.

Example:

```http
Cache-Control: public, max-age=3600
```

Important directives:

| Directive | Meaning |
| --- | --- |
| `public` | Allows shared caches to store the response |
| `private` | Restricts storage to private caches |
| `no-cache` | Allows storage but requires successful validation before reuse |
| `no-store` | Instructs caches not to store the response |
| `max-age` | Defines freshness lifetime in seconds |
| `s-maxage` | Defines freshness lifetime for shared caches |
| `must-revalidate` | Requires validation after the response becomes stale |
| `immutable` | Indicates the resource is not expected to change while fresh |
| `stale-while-revalidate` | Allows stale reuse while asynchronous revalidation occurs |
| `stale-if-error` | Allows stale reuse when an error prevents successful validation |

# 🗁 public

The `public` directive indicates that a response may be stored by shared caches, including CDNs and proxy caches.

Example:

```http
Cache-Control: public, max-age=86400
```

This is commonly appropriate for public static resources.

Do not use it blindly for personalized or sensitive responses.

# 🗁 private

The `private` directive indicates that a response is intended for a single user and should not be stored by shared caches.

Example:

```http
Cache-Control: private, max-age=600
```

It is useful for user-specific responses that can safely be stored in the user's private browser cache.

# 🗁 no-cache

The `no-cache` directive does not mean that a response cannot be stored.

It means a stored response must be successfully validated before being reused.

Example:

```http
Cache-Control: no-cache
```

The browser may store the response and later ask the server whether it is still valid.

This is useful when a resource should remain locally cached but freshness must be checked before reuse.

# 🗁 no-store

The `no-store` directive instructs caches not to store the response.

Example:

```http
Cache-Control: no-store
```

It is appropriate for responses that should not be retained by HTTP caches.

It is important to distinguish:

* `no-cache`: storage is allowed, but validation is required.
* `no-store`: storage is not allowed.

# 🗁 max-age

The `max-age` directive defines how long a response remains fresh.

Example:

```http
Cache-Control: max-age=3600
```

The response is fresh for 3600 seconds, or one hour, under the HTTP caching model.

Other examples:

```http
Cache-Control: max-age=300
```

Five minutes.

```http
Cache-Control: max-age=86400
```

One day.

```http
Cache-Control: max-age=31536000
```

One year.

Choose a freshness lifetime according to how frequently the resource changes and how updates are deployed.

# 🗁 s-maxage

The `s-maxage` directive defines freshness lifetime specifically for shared caches.

Example:

```http
Cache-Control: public, max-age=60, s-maxage=3600
```

In this example:

* Private caches use a freshness lifetime of 60 seconds.
* Shared caches use a freshness lifetime of 3600 seconds.

`s-maxage` takes precedence over `max-age` for shared caches.

# 🗁 immutable

The `immutable` directive indicates that a fresh response is not expected to change.

Example:

```http
Cache-Control: public, max-age=31536000, immutable
```

It is particularly useful for content-hashed static assets.

Example:

```text
/assets/app.8f31a2.js
/assets/styles.4bc912.css
/assets/logo.a81d09.webp
```

When the content changes, generate a new filename.

This allows the browser to safely reuse the old cached resource while new deployments reference updated filenames.

# 🗁 stale-while-revalidate

The `stale-while-revalidate` directive allows a cache to serve a stale response for a specified period while attempting to revalidate it asynchronously.

Example:

```http
Cache-Control: public, max-age=60, stale-while-revalidate=300
```

Behavior:

* The response is fresh for 60 seconds.
* After that, the cache may serve the stale response for up to another 300 seconds while revalidation occurs.

This can reduce perceived latency for frequently accessed resources.

Actual support and behavior depend on the cache implementation.

# 🗁 stale-if-error

The `stale-if-error` directive allows a cache to reuse stale content when an error prevents successful validation or retrieval.

Example:

```http
Cache-Control: public, max-age=60, stale-if-error=600
```

This can improve availability during temporary server failures.

It is useful for resources where serving slightly outdated content is better than returning an error.

# 🗁 Expires Header

The `Expires` header defines an absolute expiration date for a response.

Example:

```http
Expires: Fri, 20 Nov 2026 12:00:00 GMT
```

`Cache-Control: max-age` generally takes precedence over `Expires` when both are present.

`Expires` is an older caching mechanism and is mainly relevant for compatibility with older HTTP configurations.

# 🗁 Cache Validation

Sometimes a cached resource becomes stale.

Instead of downloading the complete resource again, the browser can ask the server whether its cached copy is still valid.

This process is called cache validation or revalidation.

Two important mechanisms are:

* ETag.
* Last-Modified.

# 🗁 ETag

An ETag is an identifier assigned by the server to a particular version of a resource.

Example response:

```http
HTTP/1.1 200 OK
ETag: "abc123"
Cache-Control: no-cache
```

When the browser later revalidates the resource, it can send:

```http
If-None-Match: "abc123"
```

If the resource has not changed, the server can respond:

```http
HTTP/1.1 304 Not Modified
```

The browser reuses its cached response body.

If the resource has changed, the server returns a new response with the updated content and validator.

ETags are useful for validating resources based on server-defined version identifiers.

# 🗁 Last-Modified

The `Last-Modified` header indicates when a resource was last modified.

Example response:

```http
HTTP/1.1 200 OK
Last-Modified: Thu, 19 Nov 2026 10:00:00 GMT
```

The browser can later send:

```http
If-Modified-Since: Thu, 19 Nov 2026 10:00:00 GMT
```

If the resource has not changed since that time, the server can respond:

```http
HTTP/1.1 304 Not Modified
```

Last-Modified provides a time-based validation mechanism.

Its precision and usefulness depend on how the server tracks resource modifications.

# 🗁 ETag vs Last-Modified

| Feature | ETag | Last-Modified |
| --- | --- | --- |
| Validation method | Resource identifier | Modification timestamp |
| Based on | Server-defined version | Modification time |
| Precision | Depends on implementation | Generally limited to HTTP-date precision |
| Request header | `If-None-Match` | `If-Modified-Since` |
| Response header | `ETag` | `Last-Modified` |

When both validators are available, HTTP conditional request rules generally give `If-None-Match` precedence over `If-Modified-Since`.

# 🗁 Conditional Requests

Conditional requests allow a client to request a resource only if certain conditions are satisfied.

Common conditional headers include:

* `If-None-Match`.
* `If-Modified-Since`.
* `If-Match`.
* `If-Unmodified-Since`.
* `If-Range`.

For ordinary cache validation, `If-None-Match` and `If-Modified-Since` are especially important.

A `304 Not Modified` response does not contain a replacement response body. The client uses the stored representation.

# 🗁 Cache Busting

Cache busting is a technique used to ensure users receive updated resources after deployment.

Suppose an application uses:

```text
/app.js
/styles.css
```

If these filenames remain unchanged, browsers may continue using cached versions according to their freshness policies.

One solution is versioned filenames:

```text
/app.v2.js
/styles.v2.css
```

A better automated approach is content hashing:

```text
/app.8f31a2.js
/styles.4bc912.css
```

When the content changes, the generated filename changes.

The HTML document references the new filenames, while old cached resources can remain available until they expire or are evicted.

# 🗁 Cache Invalidation

Cache invalidation is the process of making cached data unavailable or ensuring that outdated data is not reused.

It is one of the more difficult aspects of caching because cached copies can exist in multiple locations.

For example:

```text
Browser Cache
      |
      v
CDN Cache
      |
      v
Reverse Proxy Cache
      |
      v
Origin Server
```

Updating the origin server does not automatically guarantee that every cached copy is immediately replaced.

Common invalidation strategies:

* Versioned asset filenames.
* CDN cache purge.
* Short freshness lifetimes.
* Conditional requests.
* Application-specific invalidation.
* Explicit cache deletion.

Prefer versioned filenames for static assets because they provide predictable deployment behavior.

# 🗁 Vary Header

The `Vary` header tells caches which request headers influence the selected response representation.

Example:

```http
Vary: Accept-Encoding
```

This indicates that the response may differ depending on the request's `Accept-Encoding` header.

Another example:

```http
Vary: Accept-Language
```

This indicates that the response may differ depending on the requested language.

A cache must account for the specified request headers when deciding whether a stored response can be reused.

Incorrect `Vary` configuration can cause the wrong representation to be served.

# 🗁 Browser Cache Configuration

A web server can define different caching policies for different resource types.

Example Nginx configuration:

```nginx
location ~* \.(js|css|woff2|png|jpg|webp|avif|svg)$ {
    expires 1y;
    add_header Cache-Control "public, max-age=31536000, immutable";
}
```

This example assumes that the assets are versioned and that the application changes their URLs whenever their content changes.

HTML documents may need shorter freshness lifetimes or revalidation:

```nginx
location = /index.html {
    add_header Cache-Control "no-cache";
}
```

The exact configuration should reflect the application's deployment and caching requirements.

# 🗁 Caching in JavaScript

JavaScript applications can implement application-level caching for data that is expensive to retrieve or calculate.

Example:

```javascript
const cache = new Map();

async function getUser(id) {
  if (cache.has(id)) {
    return cache.get(id);
  }

  const response = await fetch(`/api/users/${id}`);

  if (!response.ok) {
    throw new Error("Failed to fetch user");
  }

  const user = await response.json();

  cache.set(id, user);

  return user;
}
```

This stores user data in memory during the lifetime of the JavaScript application.

However, this simple implementation does not include:

* Expiration.
* Capacity limits.
* Invalidation.
* Persistence.
* Concurrent request deduplication.

Production applications may require a more complete caching strategy.

# 🗁 Cache Expiration in JavaScript

Application-level caches often need expiration policies.

Example:

```javascript
const cache = new Map();

function setCache(key, value, ttl) {
  cache.set(key, {
    value,
    expiresAt: Date.now() + ttl
  });
}

function getCache(key) {
  const item = cache.get(key);

  if (!item) {
    return null;
  }

  if (Date.now() >= item.expiresAt) {
    cache.delete(key);
    return null;
  }

  return item.value;
}
```

Usage:

```javascript
setCache("username", "Muhammad", 60000);

console.log(getCache("username"));
```

The value expires after 60 seconds.

This is a simple in-memory example, not a replacement for HTTP caching.

# 🗁 Service Worker Caching

Service Workers can intercept network requests and implement custom caching strategies.

They are useful for:

* Offline applications.
* Progressive Web Apps.
* Static asset caching.
* Network fallback behavior.
* Application shell caching.

Service Workers commonly use the Cache Storage API.

Example:

```javascript
const CACHE_NAME = "app-v1";

const ASSETS = [
  "/",
  "/index.html",
  "/styles.css",
  "/app.js"
];

self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      return cache.addAll(ASSETS);
    })
  );
});
```

This stores the specified assets during Service Worker installation.

A complete implementation also needs activation, cleanup, and fetch handling.

# 🗁 Cache Storage API

The Cache Storage API allows applications to store and retrieve request and response pairs.

Example:

```javascript
async function saveResponse(request, response) {
  const cache = await caches.open("api-cache");

  await cache.put(request, response);
}
```

Retrieve a cached response:

```javascript
async function getCachedResponse(request) {
  const cache = await caches.open("api-cache");

  return cache.match(request);
}
```

Delete a cache:

```javascript
await caches.delete("api-cache");
```

Cache Storage is separate from the browser's ordinary HTTP cache.

Applications must define their own expiration and invalidation policies when using it.

# 🗁 Common Caching Strategies

Service Worker and application-level caching can use different strategies depending on the resource.

**Cache First**

Try the cache first. Use the network if no cached response is available.

```text
Request
   |
   v
Check Cache
   |
 +---+---+
 |       |
Found   Missing
 |       |
 v       v
Use    Fetch Network
Cache     |
           v
        Return
```

Useful for:

* Versioned static assets.
* Fonts.
* Logos.
* Stable images.

**Network First**

Try the network first. Use the cache when the network is unavailable or fails.

Useful for:

* Frequently updated content.
* Some API responses.
* Data where freshness is important.

**Stale While Revalidate**

Return a cached response immediately when available, while requesting an updated response from the network.

Useful for:

* Content that can tolerate temporary staleness.
* News lists.
* Product catalogs.
* Frequently visited pages.

**Network Only**

Always use the network without relying on the application cache.

Useful for:

* Operations requiring current server state.
* Some authentication requests.
* Critical write operations.

**Cache Only**

Use an existing cached response without making a network request.

Useful for:

* Precached offline resources.
* Application shell resources.

The appropriate strategy depends on data freshness, availability, and correctness requirements.

# 🗁 Content Delivery Network Caching

A CDN caches resources at geographically distributed edge locations.

Typical CDN caching workflow:

```text
User Request
     |
     v
CDN Edge Location
     |
     +---- Cache Hit
     |         |
     |         v
     |     Return Cached Resource
     |
     +---- Cache Miss
               |
               v
          Origin Server
               |
               v
          Cache Response
               |
               v
          Return Resource
```

Important CDN concepts:

* Cache hit.
* Cache miss.
* Cache key.
* Time to live (TTL).
* Cache purge.
* Origin fetch.
* Edge location.

A cache hit means the CDN already has a reusable response.

A cache miss means the CDN needs to retrieve the resource from another source, commonly the origin server.

# 🗁 CDN Cache-Control

CDNs can use HTTP caching headers to determine how long resources should remain cached.

Example:

```http
Cache-Control: public, max-age=60, s-maxage=3600
```

This allows private caches and shared caches to use different freshness lifetimes.

Some CDN providers also support provider-specific caching rules and headers.

Always understand the CDN's cache key, origin behavior, and override settings before configuring production caching.

# 🗁 Caching and Security

Caching must be configured carefully when responses contain user-specific or sensitive information.

Important practices:

* Avoid publicly caching private user data.
* Use appropriate `private` directives.
* Use `no-store` when a response must not be stored by HTTP caches.
* Ensure shared caches do not mix responses between users.
* Configure `Vary` correctly when request headers change the response.
* Review CDN caching rules for authenticated routes.

Example:

```http
Cache-Control: private, no-store
```

This instructs caches not to store the response and is suitable for responses requiring that behavior.

# 🗁 Measure Cache Performance

Browser developer tools help identify whether resources are being served from cache.

**Chrome DevTools Network Panel**

Inspect:

* Status codes.
* Response headers.
* Request headers.
* Transfer size.
* Resource size.
* Cache-related timing.
* Memory cache indicators.
* Disk cache indicators.

Common observations:

| Observation | Meaning |
| --- | --- |
| `200 OK` | A successful response with a representation |
| `304 Not Modified` | Cached representation can be reused after validation |
| `(memory cache)` | Resource was served from memory cache |
| `(disk cache)` | Resource was served from disk cache |
| `from ServiceWorker` | Resource was handled by a Service Worker |

A `200` response does not necessarily mean that the full resource body was transferred. Browser and DevTools indicators should be considered together.

# 🗁 Test Caching Correctly

Use different browser conditions to test caching behavior.

**Normal Reload**

Tests the browser's usual loading behavior and cache reuse.

**Hard Reload**

Requests resources again with stronger cache bypass behavior, depending on the browser.

**Disable Cache**

The DevTools Network panel provides an option to disable the browser cache while DevTools is open.

This is useful for testing first-load performance.

**Private Browsing**

Can help test behavior with a separate browsing context, although it does not perfectly simulate every first-visit or cache condition.

Always test both initial visits and repeat visits.

# 🗁 Common Caching Mistakes

* Using `no-cache` when `no-store` is required.
* Assuming `no-cache` means no storage.
* Applying long cache lifetimes to mutable files without versioning.
* Caching personalized responses publicly.
* Forgetting to invalidate CDN resources.
* Preloading resources that are already cached or unnecessary.
* Ignoring `Vary`.
* Serving outdated JavaScript after deployment.
* Using inconsistent caching policies between environments.
* Implementing application caches without expiration.
* Forgetting to clean up outdated Service Worker caches.
* Assuming every `304` response means a new resource download.

# 🗁 Practical Caching Strategy

A common production strategy separates resources by how frequently they change.

| Resource | Suggested Strategy |
| --- | --- |
| HTML documents | Revalidate frequently |
| Hashed JavaScript | Long-lived immutable cache |
| Hashed CSS | Long-lived immutable cache |
| Versioned images | Long-lived immutable cache |
| Fonts | Long-lived immutable cache |
| User-specific API data | Private caching or no-store according to requirements |
| Frequently changing API data | Short freshness lifetime or revalidation |
| Public static API data | Shared caching when appropriate |

Example response headers:

```http
# HTML
Cache-Control: no-cache

# Versioned JavaScript
Cache-Control: public, max-age=31536000, immutable

# Versioned CSS
Cache-Control: public, max-age=31536000, immutable

# Private user data
Cache-Control: private, no-store
```

These are starting points. Real applications should define policies based on resource mutability, security, and freshness requirements.

# 🗁 Caching Optimization Checklist

* [ ] Understand browser HTTP caching.
* [ ] Configure appropriate `Cache-Control` directives.
* [ ] Use `max-age` according to resource freshness.
* [ ] Understand `no-cache` versus `no-store`.
* [ ] Use ETags or Last-Modified for revalidation.
* [ ] Use content-hashed filenames for static assets.
* [ ] Configure appropriate CDN caching.
* [ ] Understand cache invalidation.
* [ ] Configure `Vary` correctly.
* [ ] Protect personalized responses.
* [ ] Use Cache Storage when custom offline behavior is needed.
* [ ] Define expiration policies for application caches.
* [ ] Clean up outdated Service Worker caches.
* [ ] Test first-load and repeat-load performance.
* [ ] Monitor cache hits and misses.

# 🗁 Summary

Caching stores reusable resources so browsers, applications, and intermediary servers do not need to repeatedly retrieve the same data.

Important caching concepts include:

* Browser memory and disk caches.
* HTTP caching.
* Cache-Control directives.
* ETag and Last-Modified validation.
* Cache busting and invalidation.
* Service Worker Cache Storage.
* Application-level caching.
* CDN caching.
* Cache security and performance measurement.

A good caching strategy serves fresh content when needed while avoiding unnecessary downloads and server processing.
