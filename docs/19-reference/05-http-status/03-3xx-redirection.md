# HTTP 3xx Redirection Status Codes

HTTP `3xx` status codes indicate that a client must take additional action to complete a request, usually by following a redirect to another URL.

Redirection is commonly used for URL changes, domain migrations, HTTPS enforcement, canonical URLs, authentication workflows, and browser navigation.

Depending on the status code, a redirect may be temporary or permanent. Some redirects preserve the original HTTP method and request body, while others may allow the client to change the method to GET.

# 🗁 Overview of 3xx Status Codes

| Status Code | Status Message | Description |
|---|---|---|
| 300 | Multiple Choices | Multiple representations are available for the requested resource. |
| 301 | Moved Permanently | The resource has permanently moved to another URL. |
| 302 | Found | The resource is temporarily available at another URL. |
| 303 | See Other | The client should retrieve another resource, generally using GET. |
| 304 | Not Modified | The resource has not changed since the client's cached representation. |
| 305 | Use Proxy | The resource must be accessed through a specified proxy. Deprecated. |
| 306 | Unused | Reserved and no longer used. |
| 307 | Temporary Redirect | The resource is temporarily available at another URL, preserving the request method. |
| 308 | Permanent Redirect | The resource has permanently moved, preserving the request method. |

# 🗁 Characteristics of Redirection Responses

* Redirection responses belong to the `3xx` category.
* They generally include a `Location` header identifying another URL.
* Some redirects are temporary, while others are permanent.
* Redirect behavior can depend on the HTTP method and user-agent implementation.
* Browsers and HTTP clients may automatically follow redirects.
* Redirects can affect browser navigation, caching, search engine indexing, and API behavior.
* A redirect response does not necessarily mean that the original resource is unavailable.

# 🗁 How HTTP Redirection Works

A typical redirect workflow involves a client requesting a resource, receiving a redirection response, and making another request to the URL provided by the server.

```mermaid
sequenceDiagram
    participant C as Client
    participant S1 as Original Server
    participant S2 as Destination Server

    C->>S1: GET /old-page
    S1-->>C: 301 Moved Permanently + Location
    C->>S2: GET /new-page
    S2-->>C: 200 OK + Resource
```

# 🗁 300 Multiple Choices

The `300 Multiple Choices` status code indicates that multiple representations of a requested resource are available.

The server may provide information that allows the client or user to select the preferred representation.

# 🗁 Common Use Cases

* Content negotiation.
* Multiple language versions.
* Multiple formats of a document.
* Alternative representations of a resource.
* Specialized resource selection systems.

# 🗁 Example

```http
HTTP/1.1 300 Multiple Choices
Content-Type: application/json

{
  "message": "Multiple representations are available",
  "choices": [
    {
      "language": "en",
      "url": "/en/document"
    },
    {
      "language": "bn",
      "url": "/bn/document"
    }
  ]
}
```

# 🗁 Important Considerations

* `300` indicates that multiple choices are available.
* The response may include a representation describing the available choices.
* A `Location` header may identify a preferred choice.
* The client may need to select an appropriate representation.
* It is uncommon in ordinary web application development.

# 🗁 301 Moved Permanently

<badge color="success">301 Moved Permanently</badge>

The `301 Moved Permanently` status code indicates that the requested resource has permanently moved to a new URL.

The server generally includes a `Location` header containing the new URL.

Browsers and search engines can update their understanding of the resource location based on this permanent redirect.

# 🗁 Common Use Cases

* Moving a website to a new domain.
* Changing an old URL structure.
* Redirecting HTTP traffic to HTTPS.
* Enforcing a canonical URL.
* Moving a page to a new permanent location.
* Redirecting an outdated resource to its replacement.

# 🗁 Example: URL Migration

Client request:

```http
GET /old-page HTTP/1.1
Host: example.com
```

Server response:

```http
HTTP/1.1 301 Moved Permanently
Location: https://example.com/new-page
```

The client can follow the redirect:

```http
GET /new-page HTTP/1.1
Host: example.com
```

Final response:

```http
HTTP/1.1 200 OK
Content-Type: text/html

<h1>New Page</h1>
```

# 🗁 Example: Nginx Permanent Redirect

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    return 301 https://example.com$request_uri;
}
```

This configuration redirects HTTP requests to the HTTPS version of the same URL path and query string.

# 🗁 Important Considerations

* Use `301` when a resource has permanently moved.
* Include the correct destination in the `Location` header.
* Browsers may cache permanent redirects.
* Search engines generally treat `301` as a strong permanent redirect signal.
* Avoid unnecessary redirect chains.
* Ensure the destination URL is accessible and correct.
* Be careful when redirecting POST requests because some clients may change the request method when following a `301` response.

# 🗁 302 Found

<badge color="success">302 Found</badge>

The `302 Found` status code indicates that the requested resource is temporarily available at another URL.

The original URL remains valid, and clients should continue using it for future requests.

# 🗁 Common Use Cases

* Temporary website maintenance.
* Temporary campaign landing pages.
* Short-term URL redirection.
* Redirecting users after login.
* Temporary resource relocation.
* A/B testing and temporary navigation workflows.

# 🗁 Example

Request:

```http
GET /dashboard HTTP/1.1
Host: example.com
```

Response:

```http
HTTP/1.1 302 Found
Location: https://example.com/temporary-dashboard
```

# 🗁 Example: Express.js

```javascript
import express from "express";

const app = express();

app.get("/temporary-page", (req, res) => {
  return res.redirect(302, "/new-temporary-page");
});

app.listen(3000);
```

# 🗁 Important Considerations

* Use `302` for temporary redirection.
* The original URL should remain the canonical location when the move is temporary.
* Browsers generally follow the redirect automatically.
* Some clients may change POST requests to GET when following a `302`.
* Use `307 Temporary Redirect` when preserving the original request method is required.
* Do not use `302` for a permanent URL migration.

# 🗁 303 See Other

<badge color="success">303 See Other</badge>

The `303 See Other` status code indicates that the client should retrieve another resource using GET, or HEAD when the original request method was HEAD.

It is commonly used in the Post/Redirect/Get (PRG) pattern to prevent accidental resubmission of form data when users refresh a page.

# 🗁 Common Use Cases

* Form submission workflows.
* Redirecting after a successful POST request.
* Payment confirmation pages.
* Order submission workflows.
* Redirecting clients to a result page.
* Separating resource creation from subsequent resource retrieval.

# 🗁 Post/Redirect/Get Workflow

The Post/Redirect/Get pattern prevents the browser from directly resubmitting the original POST request when a user refreshes the resulting page.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Application Server

    B->>S: POST /orders
    S->>S: Process Order
    S-->>B: 303 See Other + Location: /orders/101
    B->>S: GET /orders/101
    S-->>B: 200 OK + Order Details
```

# 🗁 Example

Client request:

```http
POST /orders HTTP/1.1
Host: example.com
Content-Type: application/json

{
  "productId": 101,
  "quantity": 2
}
```

Server response:

```http
HTTP/1.1 303 See Other
Location: /orders/501
```

The client then retrieves the resulting resource:

```http
GET /orders/501 HTTP/1.1
Host: example.com
```

# 🗁 Example: Express.js

```javascript
app.post("/orders", async (req, res) => {
  const order = await createOrder(req.body);

  return res.redirect(303, `/orders/${order.id}`);
});

app.get("/orders/:id", async (req, res) => {
  const order = await findOrderById(req.params.id);

  if (!order) {
    return res.status(404).json({
      error: "Order not found"
    });
  }

  return res.json(order);
});
```

# 🗁 Important Considerations

* `303` directs the client to retrieve another resource.
* It generally changes the follow-up request to GET.
* HEAD remains HEAD when following a `303`.
* It is useful for implementing Post/Redirect/Get.
* It should not be confused with `307` or `308`, which preserve the original request method.

# 🗁 304 Not Modified

<badge color="success">304 Not Modified</badge>

The `304 Not Modified` status code indicates that the requested resource has not changed according to the client's conditional request validators.

It allows browsers and HTTP clients to reuse a previously cached representation instead of downloading the complete resource again.

This improves performance and reduces unnecessary network traffic.

# 🗁 Common Use Cases

* Browser caching.
* Static file caching.
* API response caching.
* Conditional GET requests.
* Resource validation using entity tags.
* Resource validation using modification timestamps.

# 🗁 How Conditional Requests Work

1. The client downloads a resource.
2. The server returns the resource with a validator, such as an ETag.
3. The client stores the representation and its validator.
4. Later, the client sends a conditional request.
5. The server checks whether the resource has changed.
6. If it has not changed, the server returns `304 Not Modified`.
7. The client reuses its cached representation.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: GET /styles.css
    S-->>C: 200 OK + ETag + CSS
    C->>C: Cache CSS and ETag
    C->>S: GET /styles.css + If-None-Match
    S->>S: Compare ETag
    S-->>C: 304 Not Modified
    C->>C: Reuse Cached CSS
```

# 🗁 Example: ETag Validation

Initial request:

```http
GET /styles.css HTTP/1.1
Host: example.com
```

Initial response:

```http
HTTP/1.1 200 OK
Content-Type: text/css
ETag: "abc123"
Cache-Control: max-age=0, must-revalidate

body {
    font-family: sans-serif;
}
```

Subsequent request:

```http
GET /styles.css HTTP/1.1
Host: example.com
If-None-Match: "abc123"
```

Server response:

```http
HTTP/1.1 304 Not Modified
ETag: "abc123"
Cache-Control: max-age=0, must-revalidate
```

The client reuses the previously cached CSS representation.

# 🗁 Important Conditional Request Headers

| Header | Purpose |
|---|---|
| `If-None-Match` | Checks whether the resource's entity tag differs from the supplied validator. |
| `If-Modified-Since` | Checks whether the resource has been modified since a specified date. |
| `ETag` | Identifies a specific representation version. |
| `Last-Modified` | Indicates when the resource was last modified. |
| `Cache-Control` | Controls caching and revalidation behavior. |

# 🗁 Important Considerations

* `304` is primarily associated with conditional GET and HEAD requests.
* It does not contain a response body.
* It allows the client to reuse a cached representation.
* It is not an ordinary successful response containing the resource itself.
* The server should provide applicable cache-related headers.
* Entity tags are generally more precise than modification timestamps.
* A `304` response does not mean that the client must download the resource again.

# 🗁 305 Use Proxy

The `305 Use Proxy` status code historically indicated that the requested resource must be accessed through a specified proxy.

It is deprecated and should not be used in modern HTTP applications.

# 🗁 Historical Example

```http
HTTP/1.1 305 Use Proxy
Location: http://proxy.example.com:8080
```

# 🗁 Important Considerations

* `305` is deprecated.
* Modern browsers and HTTP clients should not rely on it.
* Proxy configuration should be handled through supported client, operating-system, or network configuration mechanisms.
* Do not implement new applications using this status code.

# 🗁 306 Unused

The `306` status code is reserved and currently unused.

It was associated with an earlier HTTP specification but is no longer defined for active use.

# 🗁 Important Considerations

* `306` should not be generated by modern HTTP applications.
* It has no standard current operational meaning.
* It remains reserved in the HTTP status-code space.

# 🗁 307 Temporary Redirect

<badge color="success">307 Temporary Redirect</badge>

The `307 Temporary Redirect` status code indicates that the requested resource is temporarily available at another URL.

Unlike `302`, a `307` redirect requires the client to preserve the original request method and request content when following the redirect.

# 🗁 Common Use Cases

* Temporary API endpoint relocation.
* Redirecting POST requests without changing their method.
* Temporary service migration.
* Temporary authentication or authorization workflows.
* Redirecting requests to another server while preserving request semantics.

# 🗁 Example: POST Request

Original request:

```http
POST /api/orders HTTP/1.1
Host: example.com
Content-Type: application/json

{
  "productId": 101,
  "quantity": 2
}
```

Server response:

```http
HTTP/1.1 307 Temporary Redirect
Location: https://api.example.com/v2/orders
```

The client follows the redirect while preserving the POST method and request content:

```http
POST /v2/orders HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
  "productId": 101,
  "quantity": 2
}
```

# 🗁 Important Considerations

* Use `307` when a redirect is temporary and the original method must be preserved.
* The request body must also be preserved when following the redirect.
* The client must be capable of replaying the request body.
* The destination must be appropriate for receiving the original request.
* Consider authentication credentials and sensitive request data when redirecting to another origin.
* Do not use `307` for permanent URL changes.

# 🗁 308 Permanent Redirect

<badge color="success">308 Permanent Redirect</badge>

The `308 Permanent Redirect` status code indicates that the requested resource has permanently moved to another URL.

It preserves the original HTTP request method and request content when the client follows the redirect.

It is the permanent counterpart of `307 Temporary Redirect`.

# 🗁 Common Use Cases

* Permanent API endpoint migration.
* Permanent URL restructuring.
* Moving a POST endpoint to a new location.
* Permanent resource relocation while preserving request semantics.
* Domain migration where request methods must remain unchanged.

# 🗁 Example

Original request:

```http
POST /api/v1/orders HTTP/1.1
Host: example.com
Content-Type: application/json

{
  "productId": 101,
  "quantity": 2
}
```

Server response:

```http
HTTP/1.1 308 Permanent Redirect
Location: https://api.example.com/v2/orders
```

The client follows the redirect while preserving the original request:

```http
POST /v2/orders HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
  "productId": 101,
  "quantity": 2
}
```

# 🗁 Important Considerations

* Use `308` for permanent redirection.
* The original request method must be preserved.
* The request body must be preserved when following the redirect.
* Permanent redirects may be cached by clients.
* Search engines generally treat `308` as a permanent redirect signal.
* Ensure the destination endpoint supports the original request method and content.

# 🗁 Comparison of HTTP Redirect Status Codes

| Status Code | Redirect Type | Request Method Behavior |
|---|---|---|
| `301` | Permanent | Some clients may change POST to GET. |
| `302` | Temporary | Some clients may change POST to GET. |
| `303` | See Other | Changes to GET, except HEAD remains HEAD. |
| `307` | Temporary | Preserves the original method and content. |
| `308` | Permanent | Preserves the original method and content. |

# 🗁 Understanding Temporary and Permanent Redirects

| Redirect Type | Status Codes | Meaning |
|---|---|---|
| Permanent redirect | `301`, `308` | Resource has permanently moved. |
| Temporary redirect | `302`, `307` | Resource is temporarily available elsewhere. |
| Method-changing redirect | `303` | Client retrieves another resource using GET or HEAD. |
| Conditional response | `304` | Cached representation can be reused. |
| Multiple choices | `300` | Multiple representations are available. |

# 🗁 Choosing the Correct Redirect Status Code

```mermaid
flowchart TD
    A["Need to Return a 3xx Response"] --> B{"Has the resource moved?"}
    B -->|No| C{"Is the request conditional and unchanged?"}
    C -->|Yes| D["304 Not Modified"]
    C -->|No| E{"Are multiple representations available?"}
    E -->|Yes| F["300 Multiple Choices"]
    E -->|No| G["Consider Another Status Category"]
    B -->|Yes| H{"Is the move permanent?"}
    H -->|Yes| I{"Must the original method be preserved?"}
    I -->|Yes| J["308 Permanent Redirect"]
    I -->|No| K["301 Moved Permanently"]
    H -->|No| L{"Must the original method be preserved?"}
    L -->|Yes| M["307 Temporary Redirect"]
    L -->|No| N{"Should the client retrieve another resource?"}
    N -->|Yes| O["303 See Other"]
    N -->|No| P["302 Found"]
```

The diagram is a practical selection guide. Actual redirect behavior should follow the semantics of the request method and the intended application workflow.

# 🗁 Redirect Chains

A redirect chain occurs when a client is redirected through multiple URLs before reaching the final destination.

Example:

```text
https://example.com/old
        |
        v
https://www.example.com/old
        |
        v
https://www.example.com/new
        |
        v
https://www.example.com/new/
        |
        v
200 OK
```

# 🗁 Problems Caused by Redirect Chains

* Additional HTTP requests.
* Increased page-loading time.
* Unnecessary network overhead.
* More complex debugging.
* Potential redirect loops.
* Reduced efficiency for crawlers and automated clients.

# 🗁 Best Practices for Redirect Management

* Redirect directly to the final destination.
* Avoid unnecessary redirect chains.
* Remove outdated redirect rules when they are no longer needed.
* Ensure that redirects do not create loops.
* Use permanent redirects only when the resource has genuinely moved permanently.
* Use temporary redirects for short-term changes.
* Preserve request methods when required.
* Test redirects for GET, POST, PUT, PATCH, and DELETE requests where applicable.
* Ensure that query parameters are preserved when required.
* Validate redirect destinations before deploying configuration changes.

# 🗁 Redirect Loops

A redirect loop occurs when two or more URLs continuously redirect to one another.

Example:

```mermaid
flowchart TD
    A["https://example.com/page-a"] --> B["https://example.com/page-b"]
    B --> A
    A --> B
```

# 🗁 Common Causes of Redirect Loops

* Conflicting web server redirect rules.
* Incorrect HTTPS enforcement.
* Reverse proxy configuration problems.
* Application-level redirect logic.
* Incorrect domain canonicalization.
* Authentication middleware redirecting repeatedly.
* CDN and origin server redirect conflicts.

# 🗁 Troubleshooting Redirect Loops

```bash
# Inspect the initial response
curl -I https://example.com

# Follow redirects and display each response
curl -IL https://example.com

# Display detailed request and response information
curl -v -L https://example.com

# Limit the number of redirects
curl -L --max-redirs 5 -I https://example.com
```

Check the following:

1. Inspect the `Location` header in every redirect response.
2. Identify which server or intermediary generates each redirect.
3. Review Nginx, Apache, application, and CDN redirect rules.
4. Verify HTTP-to-HTTPS configuration.
5. Check canonical domain settings.
6. Confirm reverse proxy headers and application URL detection.
7. Remove conflicting or redundant redirect rules.

# 🗁 Nginx Redirect Examples

### 🖆  Permanent HTTP to HTTPS Redirect

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    return 301 https://example.com$request_uri;
}
```

### 🖆  Redirect an Old URL to a New URL

```nginx
server {
    listen 443 ssl;
    server_name example.com;

    location = /old-page {
        return 301 /new-page;
    }
}
```

### 🖆  Temporary Redirect

```nginx
server {
    listen 443 ssl;
    server_name example.com;

    location = /maintenance {
        return 302 /maintenance-notice;
    }
}
```

### 🖆  Redirect a Domain

```nginx
server {
    listen 443 ssl;
    server_name old-example.com;

    return 301 https://example.com$request_uri;
}
```

Always validate the configuration before reloading Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

# 🗁 Apache Redirect Examples

### 🖆  Permanent Redirect

```apache
Redirect permanent /old-page https://example.com/new-page
```

### 🖆  Temporary Redirect

```apache
Redirect temp /temporary-page https://example.com/notice
```

### 🖆  Redirect an Entire Domain

```apache
RewriteEngine On

RewriteCond %{HTTP_HOST} ^old-example\.com$ [NC]
RewriteRule ^(.*)$ https://example.com/$1 [R=301,L]
```

# 🗁 SEO Considerations

Redirects are important for search engine optimization because they communicate changes in resource locations.

| Status Code | SEO Consideration |
|---|---|
| `301` | Commonly used for permanent URL changes. |
| `302` | Used for temporary URL changes. |
| `303` | Primarily used for application navigation and form workflows. |
| `307` | Temporary redirect that preserves the request method. |
| `308` | Permanent redirect that preserves the request method. |
| `304` | Supports cache validation rather than indicating a URL migration. |

Best practices:

* Redirect old URLs to their most relevant replacement pages.
* Update internal links to point directly to final URLs.
* Update XML sitemaps after permanent URL migrations.
* Avoid redirecting unrelated pages to the homepage.
* Keep canonical tags consistent with the final destination.
* Monitor broken redirects and redirect chains.
* Preserve relevant query parameters when required.

# 🗁 Testing Redirects with curl

```bash
# Inspect response headers
curl -I https://example.com/old-page

# Follow redirects
curl -L https://example.com/old-page

# Show all redirect responses
curl -IL https://example.com/old-page

# Display redirect details
curl -v -L https://example.com/old-page

# Limit the number of redirects
curl -L --max-redirs 10 -I https://example.com/old-page

# Show the final HTTP status code
curl -s -L -o /dev/null -w "%{http_code}\n" https://example.com/old-page

# Show the final destination URL
curl -s -L -o /dev/null -w "%{url_effective}\n" https://example.com/old-page
```

# 🗁 Best Practices

* Use `301` or `308` for permanent redirects.
* Use `302` or `307` for temporary redirects.
* Use `303` when the client should retrieve another resource using GET or HEAD.
* Use `304` for successful conditional cache validation.
* Preserve the original HTTP method when the operation requires it.
* Provide a valid `Location` header for redirects that identify another URL.
* Avoid redirect loops and unnecessary redirect chains.
* Keep redirect rules centralized where practical.
* Test redirects before deploying changes.
* Monitor redirect behavior in production.
* Ensure that sensitive request data is not unintentionally exposed to another origin.
* Use HTTPS for destination URLs whenever appropriate.

# 🗁 Official References

* [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [RFC 9111 – HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
* [RFC 7538 – Permanent Redirect](https://www.rfc-editor.org/rfc/rfc7538)
* [RFC 7231 – HTTP/1.1 Semantics and Content](https://www.rfc-editor.org/rfc/rfc7231)
* [MDN – HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
* [Google Search Central – Redirects and Google Search](https://developers.google.com/search/docs/crawling-indexing/301-redirects)
