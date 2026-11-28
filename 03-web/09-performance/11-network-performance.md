# Network Performance

Network performance refers to how efficiently data travels between a web application, its servers, and users' devices.

It directly affects how quickly a website loads, how smoothly it responds, and how reliably it works across different network conditions.

Network performance optimization focuses on reducing unnecessary data transfer, minimizing latency, improving resource delivery, and making efficient use of browser and server capabilities.

Important network performance factors include:

* Latency.
* Bandwidth.
* Throughput.
* Packet loss.
* DNS resolution time.
* Connection establishment time.
* TLS handshake time.
* Server response time.
* Resource transfer size.
* Network request count.

# 🗁 Latency

Latency is the time required for data to travel between two points in a network.

In web development, latency commonly describes the delay between a browser sending a request and receiving a response.

For example:

```text
Browser
   |
   | HTTP Request
   v
Server
   |
   | HTTP Response
   v
Browser
```

If a server is geographically far from a user, network latency may increase.

High latency can cause:

* Slow page loading.
* Delayed API responses.
* Slower navigation.
* Poor application responsiveness.

Reducing unnecessary network round trips is an important optimization technique.

# 🗁 Bandwidth

Bandwidth represents the maximum data transfer capacity of a network connection over a given period.

It is commonly measured in:

* Kbps.
* Mbps.
* Gbps.

For example, a connection with a bandwidth of 100 Mbps has a theoretical capacity of 100 megabits per second.

Higher bandwidth allows more data to be transferred simultaneously, but it does not automatically eliminate latency.

# 🗁 Throughput

Throughput is the actual amount of data successfully transferred over a network during a given period.

Unlike bandwidth, throughput reflects real transfer performance.

Throughput can be affected by:

* Network congestion.
* Packet loss.
* Server limitations.
* Protocol overhead.
* Available bandwidth.
* Connection quality.

A high-bandwidth connection may still have low throughput under unfavorable network conditions.

# 🗁 DNS Resolution

Before connecting to a domain, the browser generally needs to resolve its hostname into an IP address.

Example:

```text
https://example.com
        |
        v
DNS Resolution
        |
        v
93.184.216.34
        |
        v
Connect to Server
```

DNS resolution introduces an additional step before the connection can be established.

Optimization techniques include:

* Using reliable DNS infrastructure.
* Avoiding unnecessary third-party domains.
* Using DNS caching.
* Applying `dns-prefetch` for important external domains.

Example:

```html
<link
  rel="dns-prefetch"
  href="//fonts.googleapis.com"
/>
```

DNS prefetching asks the browser to resolve a hostname early.

Use it selectively for domains that the page is likely to contact.

# 🗁 Preconnect to Important Origins

A browser may need to perform several operations before downloading a resource:

* DNS resolution.
* TCP connection establishment.
* TLS negotiation for HTTPS connections.

The `preconnect` resource hint allows the browser to establish an early connection to another origin.

Example:

```html
<link
  rel="preconnect"
  href="https://fonts.googleapis.com"
/>

<link
  rel="preconnect"
  href="https://fonts.gstatic.com"
  crossorigin
/>
```

Preconnect can reduce connection setup time when the browser later requests resources from those origins.

Use it for important third-party origins rather than every external domain.

# 🗁 HTTP Requests and Network Overhead

Every network request introduces some overhead.

A page may request:

* HTML documents.
* CSS files.
* JavaScript files.
* Images.
* Fonts.
* API responses.
* Third-party resources.

Excessive requests can increase loading time, especially on high-latency networks.

Optimization strategies:

* Remove unused resources.
* Combine small resources when appropriate.
* Reduce unnecessary third-party scripts.
* Use efficient asset bundling.
* Avoid duplicate downloads.
* Use browser caching.
* Load noncritical resources later.

Modern HTTP protocols can efficiently handle multiple requests over a connection, so reducing request count should not be treated as an absolute goal. Resource size, dependency order, and connection behavior matter too.

# 🗁 Reduce HTTP Request Payloads

Large request and response payloads consume bandwidth and increase transfer time.

For example, an API might return unnecessary information:

```json
{
  "id": 101,
  "name": "Product",
  "description": "Product description",
  "price": 1200,
  "internalNotes": "Internal information",
  "unusedMetadata": {
    "createdBy": "admin",
    "updatedBy": "system"
  }
}
```

If the frontend only needs an ID, name, and price, the API should avoid sending unnecessary fields.

Example:

```json
{
  "id": 101,
  "name": "Product",
  "price": 1200
}
```

Useful strategies:

* Return only required fields.
* Paginate large collections.
* Avoid duplicate data.
* Use compact response structures.
* Avoid unnecessarily large nested objects.

# 🗁 Compression

HTTP compression reduces the size of text-based resources before they are transferred.

Common compression algorithms include:

* Gzip.
* Brotli.
* Zstandard, where supported by the relevant infrastructure and clients.

Brotli is widely used for compressing web resources such as HTML, CSS, JavaScript, and JSON.

Example response header:

```http
Content-Encoding: br
Content-Type: text/html
```

The browser decompresses the response automatically.

Compression is especially useful for:

* HTML.
* CSS.
* JavaScript.
* JSON.
* SVG.

Already-compressed resources such as JPEG, WebP, AVIF, and WOFF2 generally gain little from additional HTTP compression.

# 🗁 HTTP/1.1

HTTP/1.1 is an older version of the HTTP protocol.

Important characteristics:

* Persistent connections through keep-alive.
* Request pipelining support, although it is rarely used.
* Multiple connections may be opened to improve parallel downloads.
* Requests on an individual connection generally follow sequential response ordering.

HTTP/1.1 can experience head-of-line blocking when a response delays subsequent responses on the same connection.

# 🗁 HTTP/2

HTTP/2 improves HTTP communication through binary framing and multiplexing.

Important features:

* Multiplexing multiple streams over a single connection.
* Header compression using HPACK.
* Stream prioritization mechanisms.
* More efficient request handling.

Example:

```text
HTTP/2 Connection
       |
       +---- Stream 1: HTML
       |
       +---- Stream 2: CSS
       |
       +---- Stream 3: JavaScript
       |
       +---- Stream 4: Image
```

Multiple streams can share one connection without the HTTP/1.1 response-ordering limitation.

However, HTTP/2 can still experience TCP-level head-of-line blocking when packet loss affects the underlying connection.

# 🗁 HTTP/3

HTTP/3 uses QUIC instead of TCP as its transport protocol.

QUIC operates over UDP and integrates TLS 1.3.

Important features:

* Independent streams.
* Reduced connection establishment latency in many situations.
* Improved behavior during packet loss.
* Connection migration.
* Integrated encryption.

HTTP/3 avoids TCP-level head-of-line blocking between independent QUIC streams.

However, network conditions and server configuration still influence actual performance.

# 🗁 HTTP Protocol Comparison

| Feature | HTTP/1.1 | HTTP/2 | HTTP/3 |
| --- | --- | --- | --- |
| Transport | TCP | TCP | QUIC over UDP |
| Multiplexing | No | Yes | Yes |
| Header compression | No standardized compression | HPACK | QPACK |
| Encryption | Optional | Commonly HTTPS | Required |
| TCP head-of-line blocking | Yes | Yes | Not applicable to QUIC streams |
| Connection migration | No | No | Supported |

# 🗁 Keep-Alive Connections

Persistent connections allow multiple HTTP requests to reuse an established connection.

HTTP/1.1 enables persistent connections by default unless connection management indicates otherwise.

Example:

```http
Connection: keep-alive
```

Reusing connections avoids repeatedly performing connection establishment and TLS negotiation.

HTTP/2 and HTTP/3 also use persistent connections, with their own connection management mechanisms.

# 🗁 Reduce Third-Party Requests

Third-party resources can introduce additional network dependencies.

Examples include:

* Analytics scripts.
* Advertising platforms.
* External fonts.
* Embedded videos.
* Chat widgets.
* Social media integrations.

These resources can introduce:

* DNS resolution overhead.
* Additional connection setup.
* External server dependencies.
* More JavaScript execution.
* Privacy and reliability considerations.

Optimization strategies:

* Remove unused integrations.
* Load nonessential scripts asynchronously.
* Use `preconnect` for critical third-party origins.
* Lazy-load embedded content.
* Self-host suitable assets when appropriate.
* Monitor third-party request performance.

# 🗁 Lazy Loading Network Resources

Lazy loading delays resource loading until it is needed.

For images:

```html
<img
  src="/images/article.webp"
  loading="lazy"
  width="800"
  height="450"
  alt="Article image"
/>
```

For iframes:

```html
<iframe
  src="https://example.com/embed"
  loading="lazy"
  title="Embedded content"
></iframe>
```

For JavaScript modules:

```javascript
button.addEventListener("click", async () => {
  const module = await import("./dashboard.js");

  module.initializeDashboard();
});
```

Lazy loading can reduce initial network activity and defer nonessential resources.

Avoid delaying resources required for the initial viewport or critical user interactions.

# 🗁 Resource Hints

Resource hints provide information to the browser about resources it may need.

Important hints:

| Hint | Purpose |
| --- | --- |
| `dns-prefetch` | Resolve a hostname early |
| `preconnect` | Establish an early connection |
| `preload` | Fetch an important resource early |
| `prefetch` | Fetch a resource that may be needed for future navigation |
| `modulepreload` | Fetch and prepare a JavaScript module and its dependencies |

Example:

```html
<link
  rel="dns-prefetch"
  href="//api.example.com"
/>

<link
  rel="preconnect"
  href="https://api.example.com"
/>

<link
  rel="preload"
  href="/fonts/inter.woff2"
  as="font"
  type="font/woff2"
  crossorigin
/>

<link
  rel="prefetch"
  href="/pages/dashboard.html"
/>
```

Use resource hints carefully. Fetching unnecessary resources can compete with more important downloads.

# 🗁 Optimize JavaScript Delivery

JavaScript can significantly affect network performance because large bundles take longer to download.

Strategies include:

* Minification.
* Tree shaking.
* Code splitting.
* Dynamic imports.
* Removing unused dependencies.
* Compression.
* Browser caching.
* Avoiding duplicate libraries.

Example:

```javascript
async function loadEditor() {
  const { initializeEditor } = await import("./editor.js");

  initializeEditor();
}
```

The editor module is downloaded when the function is called instead of being included in the initial application bundle.

# 🗁 Optimize API Requests

API requests are an important part of modern web application performance.

Consider an application that loads a dashboard.

Poor implementation:

```javascript
const users = await fetch("/api/users").then((response) => {
  return response.json();
});

const orders = await fetch("/api/orders").then((response) => {
  return response.json();
});

const reports = await fetch("/api/reports").then((response) => {
  return response.json();
});
```

These independent requests execute sequentially.

Improved implementation:

```javascript
const [users, orders, reports] = await Promise.all([
  fetch("/api/users").then((response) => response.json()),
  fetch("/api/orders").then((response) => response.json()),
  fetch("/api/reports").then((response) => response.json())
]);
```

Independent requests can execute concurrently.

Use `Promise.all()` when all results are required and one failure should reject the combined operation.

For independent operations where partial results are useful, consider `Promise.allSettled()`.

Other API optimization techniques:

* Pagination.
* Filtering on the server.
* Request deduplication.
* Caching.
* Debouncing search requests.
* Avoiding unnecessary polling.
* Batching operations when appropriate.

# 🗁 Avoid Request Waterfalls

A request waterfall occurs when one request must complete before another request can begin.

Example:

```text
Request A
    |
    v
Response A
    |
    v
Request B
    |
    v
Response B
    |
    v
Request C
```

This creates sequential waiting time.

When requests are independent, start them concurrently.

When requests depend on one another, consider whether the API can provide the required data through a combined response.

Reducing unnecessary dependency chains can improve application loading time.

# 🗁 Use Browser Caching

Browser caching stores previously downloaded resources so they can be reused.

Common cacheable resources include:

* JavaScript files.
* CSS files.
* Images.
* Fonts.
* Static documents.

Example:

```http
Cache-Control: public, max-age=31536000, immutable
```

This policy is suitable for versioned static assets whose URLs change when their contents change.

For frequently updated resources, use an appropriate shorter caching policy or revalidation strategy.

Caching is covered in more detail in the dedicated caching document.

# 🗁 Use a Content Delivery Network

A Content Delivery Network (CDN) distributes content through geographically distributed servers.

Instead of every user downloading assets from one distant origin server, users can often retrieve cached resources from a closer edge location.

Benefits:

* Reduced network latency.
* Faster static resource delivery.
* Reduced origin server load.
* Better handling of traffic spikes.
* Improved global availability.

Common CDN resources include:

* Images.
* CSS.
* JavaScript.
* Fonts.
* Videos.
* Static documents.

A CDN does not automatically make every request faster. Cache configuration, geographic placement, origin performance, and resource type matter.

# 🗁 Network Connection Reuse

Connection reuse allows multiple requests to share an existing network connection.

Benefits:

* Reduced connection establishment overhead.
* Fewer DNS and TLS handshakes.
* Better resource transfer efficiency.
* Reduced network overhead.

Modern HTTP protocols support efficient connection reuse and multiplexing.

Avoid unnecessary hostname fragmentation when resources can be served efficiently from a smaller number of origins.

# 🗁 Optimize Network Payloads with Pagination

Large API responses can consume significant bandwidth and memory.

Instead of returning thousands of records at once, divide data into smaller pages.

Example:

```javascript
async function getUsers(page = 1, limit = 20) {
  const response = await fetch(
    `/api/users?page=${page}&limit=${limit}`
  );

  if (!response.ok) {
    throw new Error("Failed to load users");
  }

  return response.json();
}
```

Pagination helps:

* Reduce response size.
* Improve initial rendering.
* Reduce memory usage.
* Avoid unnecessary data transfer.

Cursor-based pagination can be more suitable than offset pagination for large or frequently changing datasets.

# 🗁 Debounce and Throttle Network Requests

Search fields can generate excessive requests when users type quickly.

Debouncing delays execution until the user stops typing for a specified period.

Example:

```javascript
function debounce(callback, delay) {
  let timeoutId;

  return (...args) => {
    clearTimeout(timeoutId);

    timeoutId = setTimeout(() => {
      callback(...args);
    }, delay);
  };
}

const searchUsers = debounce(async (query) => {
  const response = await fetch(
    `/api/users?search=${encodeURIComponent(query)}`
  );

  const users = await response.json();

  console.log(users);
}, 300);
```

Throttling limits how frequently a function can execute.

Use debouncing for search input and throttling for frequent events such as scroll-driven network operations.

For search interfaces, also consider aborting outdated requests so slower responses do not overwrite newer results.

# 🗁 Monitor Network Performance

Browser developer tools provide detailed information about network activity.

**Chrome DevTools Network Panel**

Inspect:

* Request URL.
* HTTP method.
* Status code.
* Resource type.
* Transferred size.
* Resource size.
* Request priority.
* Initiator.
* Timing information.
* Response headers.
* Request headers.

**Network Waterfall**

The waterfall displays the timing of individual requests.

Important phases may include:

* Queueing.
* Stalled.
* DNS lookup.
* Initial connection.
* SSL negotiation.
* Request sent.
* Waiting for server response.
* Content download.

The exact timing phases displayed depend on the browser and protocol.

**Network Throttling**

Test performance under different network conditions:

* Fast connection.
* Slow connection.
* High latency.
* Limited bandwidth.
* Offline mode.

This helps identify problems that may not appear on a fast development connection.

# 🗁 Measure Network Performance with Resource Timing

The Resource Timing API provides detailed timing information for network resources.

Example:

```javascript
const resources = performance.getEntriesByType("resource");

console.table(
  resources.map((resource) => ({
    name: resource.name,
    duration: resource.duration,
    transferSize: resource.transferSize,
    decodedBodySize: resource.decodedBodySize
  }))
);
```

Important properties:

| Property | Description |
| --- | --- |
| `name` | Resource URL |
| `duration` | Total recorded resource timing duration |
| `startTime` | Resource timing start |
| `responseStart` | Time when the first response byte was received |
| `responseEnd` | Time when the response finished |
| `transferSize` | Transferred resource size, including response headers where available |
| `encodedBodySize` | Encoded response body size |
| `decodedBodySize` | Decoded response body size |

For cross-origin resources, some timing details and size information may be restricted unless the server provides an appropriate `Timing-Allow-Origin` response header.

# 🗁 Network Performance and Core Web Vitals

Network performance can influence all three Core Web Vitals.

| Metric | Network Performance Relationship |
| --- | --- |
| LCP | Resource discovery, server response, and image or font transfer affect loading time |
| INP | Network-dependent interactions can feel slow when application responses depend on delayed requests |
| CLS | Delayed resources can contribute to layout shifts when space is not reserved |

Network optimization should be considered alongside rendering and JavaScript optimization.

# 🗁 Practical Network Optimization Workflow

A practical workflow for improving network performance:

```text
Measure Existing Performance
          |
          v
Identify Slow Requests
          |
          v
Analyze Request Waterfall
          |
          v
Reduce Payload Sizes
          |
          v
Optimize Connections
          |
          v
Configure Compression
          |
          v
Improve Caching and CDN
          |
          v
Retest Under Realistic Conditions
```

Recommended steps:

* Open the Network panel.
* Reload the page with caching disabled for a baseline test.
* Identify large and slow resources.
* Inspect DNS, connection, and server response timing.
* Find unnecessary requests and dependencies.
* Optimize payloads and compression.
* Configure caching and CDN delivery.
* Test on slower networks.
* Compare performance before and after changes.

# 🗁 Common Network Performance Mistakes

* Sending unnecessarily large API responses.
* Loading resources sequentially when they are independent.
* Making too many third-party requests.
* Ignoring compression.
* Failing to configure browser caching.
* Downloading resources before they are needed.
* Preloading too many assets.
* Using unnecessary external domains.
* Ignoring DNS and connection setup overhead.
* Loading large JavaScript bundles.
* Failing to paginate large datasets.
* Testing only on fast networks.
* Assuming HTTP/3 or a CDN automatically solves every performance problem.

# 🗁 Network Performance Checklist

* [ ] Measure network activity using DevTools.
* [ ] Identify large and slow resources.
* [ ] Reduce unnecessary network requests.
* [ ] Minimize API response payloads.
* [ ] Compress text-based resources.
* [ ] Use efficient HTTP protocols.
* [ ] Reuse network connections.
* [ ] Use `dns-prefetch` selectively.
* [ ] Use `preconnect` for critical external origins.
* [ ] Preload only important resources.
* [ ] Lazy-load noncritical resources.
* [ ] Optimize API request concurrency.
* [ ] Avoid unnecessary request waterfalls.
* [ ] Configure appropriate browser caching.
* [ ] Use a CDN where beneficial.
* [ ] Test with realistic network conditions.
* [ ] Monitor real-user performance.

# 🗁 Summary

Network performance optimization improves how efficiently web resources travel between browsers and servers.

Important techniques include:

* Reducing network latency and unnecessary round trips.
* Minimizing resource and API payload sizes.
* Using compression.
* Taking advantage of HTTP/2 and HTTP/3.
* Reusing connections.
* Applying resource hints.
* Optimizing API request patterns.
* Configuring browser caching.
* Using CDNs.
* Measuring network activity with browser developer tools.

The goal is to deliver required resources quickly and reliably while minimizing unnecessary network work.
