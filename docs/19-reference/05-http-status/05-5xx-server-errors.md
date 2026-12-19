# HTTP 5xx Server Error Status Codes

HTTP `5xx` status codes indicate that the server has encountered an error or is otherwise unable to fulfill a valid request.

Unlike `4xx` client errors, which generally indicate a problem with the request, `5xx` errors indicate a failure on the server side or within an intermediary server involved in processing the request.

These errors are important for backend development, API design, server administration, reverse proxy configuration, load balancing, monitoring, and production troubleshooting.

# 🗁 Overview of 5xx Status Codes

| Status Code | Status Message | Description |
|---|---|---|
| 500 | Internal Server Error | The server encountered an unexpected condition that prevented it from fulfilling the request. |
| 501 | Not Implemented | The server does not support the functionality required to fulfill the request. |
| 502 | Bad Gateway | A gateway or proxy received an invalid response from an upstream server. |
| 503 | Service Unavailable | The server is temporarily unable to handle the request. |
| 504 | Gateway Timeout | A gateway or proxy did not receive a timely response from an upstream server. |
| 505 | HTTP Version Not Supported | The server does not support the HTTP version used in the request. |
| 506 | Variant Also Negotiates | A server configuration error occurred during transparent content negotiation. |
| 507 | Insufficient Storage | The server cannot store the representation needed to complete the request. |
| 508 | Loop Detected | The server detected an infinite loop while processing a request. |
| 510 | Not Extended | Further extensions to the request are required for the server to fulfill it. |
| 511 | Network Authentication Required | The client must authenticate to gain network access. |

# 🗁 Characteristics of Server Error Responses

* `5xx` responses indicate that the server or an intermediary cannot successfully process the request.
* The request may be valid, but server-side processing has failed.
* Errors may originate from application code, databases, caches, reverse proxies, load balancers, or infrastructure.
* Temporary failures may recover without client intervention.
* Some failures require server configuration changes, application fixes, or infrastructure recovery.
* Error responses should not expose internal stack traces, database credentials, tokens, or infrastructure secrets.
* Server logs, metrics, distributed traces, and monitoring systems are essential for diagnosing these failures.

# 🗁 500 Internal Server Error

<badge color="danger">500 Internal Server Error</badge>

The `500 Internal Server Error` status code indicates that the server encountered an unexpected condition that prevented it from fulfilling the request.

It is a generic server-side error used when no more specific `5xx` status code adequately describes the failure.

# 🗁 Common Causes

* Unhandled application exceptions.
* Programming errors.
* Database connection failures.
* Incorrect server configuration.
* Missing environment variables.
* Unexpected null or undefined values.
* File permission problems.
* Dependency failures.
* Unhandled errors in middleware.
* Resource exhaustion.

### 🖆 Example

Request:

```http
GET /api/users HTTP/1.1
Host: example.com
Accept: application/json
```

Response:

```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/json

{
  "error": "Internal Server Error",
  "message": "An unexpected error occurred."
}
```

### 🖆 Example: Express.js Error Handling

```javascript
app.get("/api/users", async (req, res, next) => {
  try {
    const users = await getUsersFromDatabase();

    return res.json(users);
  } catch (error) {
    next(error);
  }
});

// Centralized error-handling middleware
app.use((error, req, res, next) => {
  console.error(error);

  if (res.headersSent) {
    return next(error);
  }

  return res.status(500).json({
    error: "Internal Server Error",
    message: "An unexpected error occurred."
  });
});
```

# 🗁 Troubleshooting

* Inspect application logs and stack traces.
* Identify unhandled exceptions.
* Verify database connectivity.
* Check environment variables and application configuration.
* Review recent deployments and code changes.
* Check filesystem permissions.
* Inspect memory and CPU utilization.
* Verify external service dependencies.
* Reproduce the failure in a controlled environment.

# 🗁 Important Considerations

* `500` should not replace more specific status codes.
* Do not expose internal exception details to public clients.
* Log the original exception securely.
* Include a request or correlation ID to help trace failures.
* Use centralized error handling in backend applications.
* Monitor the rate of `500` responses to detect production incidents.

# 🗁 501 Not Implemented

The `501 Not Implemented` status code indicates that the server does not support the functionality required to fulfill the request.

It is generally used when the server does not recognize or cannot implement the requested method or functionality.

# 🗁 Common Causes

* Unsupported HTTP methods.
* Server software lacking a required feature.
* An API operation that has not been implemented.
* Protocol functionality unsupported by the server.
* A feature required by a request that the server cannot provide.

### 🖆 Example

Request:

```http
CUSTOM /api/resource HTTP/1.1
Host: example.com
```

Response:

```http
HTTP/1.1 501 Not Implemented
Content-Type: application/json

{
  "error": "Not Implemented",
  "message": "The requested functionality is not supported by this server."
}
```

# 🗁 501 vs 405

| Status Code | Meaning | Example |
|---|---|---|
| `501 Not Implemented` | The server does not support the functionality required to fulfill the request. | Server software does not implement a requested method. |
| `405 Method Not Allowed` | The method is known but is not allowed for the target resource. | DELETE is not allowed on a read-only endpoint. |

# 🗁 Troubleshooting

* Check server software capabilities.
* Verify supported HTTP methods.
* Review API documentation.
* Inspect reverse proxy and web server configuration.
* Confirm whether the requested feature is implemented.
* Upgrade or extend server functionality when required.

# 🗁 502 Bad Gateway

<badge color="danger">502 Bad Gateway</badge>

The `502 Bad Gateway` status code indicates that a server acting as a gateway or proxy received an invalid response from an upstream server while attempting to fulfill a request.

It commonly occurs in systems using Nginx, Apache, load balancers, API gateways, or other reverse proxies.

# 🗁 Common Causes

* Upstream application server is unavailable.
* Backend process has crashed.
* Upstream server returns an invalid HTTP response.
* Incorrect reverse proxy configuration.
* DNS resolution failure for the upstream host.
* Network connectivity problems between proxy and backend.
* TLS handshake failure with an upstream server.
* Backend connection is unexpectedly closed.
* Upstream service is misconfigured.

### 🖆 Example Architecture

```mermaid
flowchart TD
    A["Client"] --> B["Reverse Proxy"]
    B --> C["Backend Application"]
    C --> D["Database"]
    B -. "Invalid upstream response" .-> E["502 Bad Gateway"]
```

### 🖆 Example Nginx Response

```http
HTTP/1.1 502 Bad Gateway
Content-Type: text/html

<html>
  <head>
    <title>502 Bad Gateway</title>
  </head>
  <body>
    <h1>502 Bad Gateway</h1>
  </body>
</html>
```

### 🖆 Example Nginx Configuration

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The backend application must be running and listening on the configured upstream address.

# 🗁 Troubleshooting

* Check whether the backend application is running.
* Verify the upstream hostname and port.
* Inspect Nginx or Apache error logs.
* Test backend connectivity directly.
* Check DNS resolution.
* Review firewall rules between proxy and backend.
* Inspect TLS certificates and upstream TLS settings.
* Check whether the backend process is crashing.
* Verify container networking when using Docker.
* Review recent deployments and configuration changes.

# 🗁 Useful Commands

```bash
# Check Nginx service status
sudo systemctl status nginx

# Test Nginx configuration
sudo nginx -t

# View Nginx error logs
sudo tail -f /var/log/nginx/error.log

# Check whether the backend port is listening
sudo ss -tulnp | grep ':3000'

# Test backend connectivity
curl -i http://127.0.0.1:3000

# Check DNS resolution
getent hosts backend.example.com

# Inspect application service logs
sudo journalctl -u my-app -f
```

# 🗁 503 Service Unavailable

<badge color="danger">503 Service Unavailable</badge>

The `503 Service Unavailable` status code indicates that the server is temporarily unable to handle the request.

This usually occurs because of temporary overload, maintenance, resource exhaustion, or service unavailability.

A `503` response may include a `Retry-After` header indicating when the client should try again.

# 🗁 Common Causes

* Server overload.
* Scheduled maintenance.
* Application temporarily unavailable.
* Too many concurrent requests.
* Database or dependency outage.
* Insufficient server resources.
* Autoscaling delays.
* Deployment or restart operations.
* Temporary service shutdown.

### 🖆 Example

```http
HTTP/1.1 503 Service Unavailable
Content-Type: application/json
Retry-After: 120

{
  "error": "Service Unavailable",
  "message": "The service is temporarily unavailable. Please try again later."
}
```

### 🖆 Example Architecture

```mermaid
flowchart TD
    A["Client Request"] --> B["Load Balancer"]
    B --> C{"Backend Healthy?"}
    C -->|Yes| D["Application Server"]
    C -->|No| E["503 Service Unavailable"]
    D --> F["Process Request"]
```

# 🗁 Troubleshooting

* Check application health.
* Inspect CPU and memory utilization.
* Verify database availability.
* Review maintenance and deployment status.
* Check load balancer health checks.
* Inspect application logs.
* Verify autoscaling configuration.
* Review connection pool limits.
* Check external dependencies.
* Confirm that sufficient capacity is available.

# 🗁 Maintenance Mode Example

An application may intentionally return `503` while undergoing maintenance.

```http
HTTP/1.1 503 Service Unavailable
Content-Type: text/html
Retry-After: 300

<html>
  <body>
    <h1>Service Temporarily Unavailable</h1>
    <p>We are performing scheduled maintenance.</p>
  </body>
</html>
```

# 🗁 Best Practices

* Use `503` for temporary unavailability.
* Include `Retry-After` when a reasonable retry time is known.
* Avoid sending unlimited traffic to an overloaded service.
* Use health checks and graceful shutdown procedures.
* Configure load balancers to route traffic only to healthy instances.
* Communicate scheduled maintenance clearly.
* Avoid retrying non-idempotent requests without suitable safeguards.

# 🗁 504 Gateway Timeout

<badge color="danger">504 Gateway Timeout</badge>

The `504 Gateway Timeout` status code indicates that a server acting as a gateway or proxy did not receive a timely response from an upstream server required to complete the request.

It commonly occurs when a reverse proxy, load balancer, or API gateway waits too long for a backend application.

# 🗁 Common Causes

* Backend application responds too slowly.
* Database queries take too long.
* External API calls exceed their timeout.
* Network latency between proxy and backend.
* Backend server is overloaded.
* Incorrect upstream timeout configuration.
* Long-running operations.
* Connection pool exhaustion.

### 🖆 Example

```http
HTTP/1.1 504 Gateway Timeout
Content-Type: application/json

{
  "error": "Gateway Timeout",
  "message": "The upstream server did not respond in time."
}
```

### 🖆 Example Architecture

```mermaid
flowchart TD
    A["Client"] --> B["API Gateway"]
    B --> C["Backend Application"]
    C --> D["Database"]
    D -. "Slow response" .-> C
    C -. "Response exceeds gateway timeout" .-> B
    B --> E["504 Gateway Timeout"]
```

# 🗁 Nginx Timeout Configuration

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3000;

    proxy_connect_timeout 10s;
    proxy_send_timeout 60s;
    proxy_read_timeout 60s;
}
```

These settings are examples, not universal recommendations. Configure timeouts according to application behavior and infrastructure limits.

# 🗁 Troubleshooting

* Inspect backend response times.
* Review database query performance.
* Check external API latency.
* Inspect reverse proxy timeout settings.
* Check network connectivity between services.
* Monitor CPU, memory, and connection pool usage.
* Identify long-running application operations.
* Review load balancer and API gateway logs.

# 🗁 502 vs 504

| Status Code | Meaning | Typical Cause |
|---|---|---|
| `502 Bad Gateway` | The gateway received an invalid response from an upstream server. | Backend returned an invalid response or the connection failed unexpectedly. |
| `504 Gateway Timeout` | The gateway did not receive a timely response from an upstream server. | Backend response exceeded the gateway's waiting period. |

# 🗁 505 HTTP Version Not Supported

The `505 HTTP Version Not Supported` status code indicates that the server does not support the HTTP major version used in the request.

It is used when the server refuses to support the protocol version required to process the request.

# 🗁 Common Causes

* Client uses an unsupported HTTP version.
* Legacy server software.
* Protocol compatibility problems.
* Incorrect HTTP version configuration.
* An intermediary does not support the requested protocol version.

### 🖆 Example

```http
GET / HTTP/2.0
Host: example.com
```

A server that does not support the requested version may respond:

```http
HTTP/1.1 505 HTTP Version Not Supported
Content-Type: text/plain

The requested HTTP version is not supported.
```

# 🗁 Troubleshooting

* Check the HTTP version supported by the server.
* Inspect web server and proxy configuration.
* Verify client protocol support.
* Review TLS and ALPN negotiation when HTTP/2 or HTTP/3 is involved.
* Upgrade server software where necessary.

# 🗁 506 Variant Also Negotiates

The `506 Variant Also Negotiates` status code indicates that a server configuration error occurred during transparent content negotiation.

It generally occurs when a negotiated variant resource is configured to participate in negotiation in a way that creates a circular or invalid negotiation process.

# 🗁 Common Causes

* Incorrect content negotiation configuration.
* Circular variant references.
* Misconfigured variant resources.
* Server-side negotiation rules that reference themselves.

### 🖆 Example

```http
HTTP/1.1 506 Variant Also Negotiates
Content-Type: text/plain

A content negotiation configuration error occurred.
```

# 🗁 Troubleshooting

* Review content negotiation configuration.
* Inspect variant resource mappings.
* Check for circular references.
* Verify server-side negotiation rules.
* Consult the documentation for the web server or content negotiation module.

# 🗁 507 Insufficient Storage

The `507 Insufficient Storage` status code is defined by WebDAV.

It indicates that the server cannot store the representation needed to complete the request.

It may occur when a storage resource is full or when the server cannot allocate sufficient storage for an operation.

# 🗁 Common Causes

* Disk space exhausted.
* Storage quota exceeded.
* WebDAV storage limitations.
* File system capacity reached.
* Insufficient allocated storage.
* Storage backend unavailable.

### 🖆 Example

```http
HTTP/1.1 507 Insufficient Storage
Content-Type: application/xml

<?xml version="1.0" encoding="utf-8"?>
<d:error xmlns:d="DAV:">
  <d:quota-not-exceeded />
</d:error>
```

The exact WebDAV error body depends on the condition being reported and the server implementation.

# 🗁 Troubleshooting

* Check available disk space.
* Inspect filesystem quotas.
* Review storage allocation.
* Check mounted volumes.
* Verify object storage or network storage availability.
* Remove unnecessary data when appropriate.
* Increase storage capacity if required.

# 🗁 Useful Commands

```bash
# Check filesystem usage
df -h

# Check inode usage
df -i

# Check directory sizes
du -sh /var/www/*

# Check mounted filesystems
findmnt

# Check block devices
lsblk

# Check user quotas where supported
quota -s
```

# 🗁 508 Loop Detected

The `508 Loop Detected` status code is defined by WebDAV.

It indicates that the server detected an infinite loop while processing a request.

It is particularly relevant to WebDAV operations involving recursive resource processing, such as directory traversal or binding relationships.

# 🗁 Common Causes

* Circular resource bindings.
* Recursive directory processing.
* Infinite traversal of linked resources.
* Incorrect WebDAV resource relationships.
* Server-side recursion errors.

### 🖆 Example

```http
HTTP/1.1 508 Loop Detected
Content-Type: application/xml

<?xml version="1.0" encoding="utf-8"?>
<d:error xmlns:d="DAV:">
  <d:responsedescription>
    A loop was detected while processing the request.
  </d:responsedescription>
</d:error>
```

# 🗁 Troubleshooting

* Inspect WebDAV resource relationships.
* Check recursive traversal logic.
* Review symbolic links and resource bindings.
* Identify circular references.
* Verify application recursion limits.
* Inspect server logs for repeated resource processing.

# 🗁 510 Not Extended

The `510 Not Extended` status code was defined by RFC 2774 for HTTP Extension Framework functionality.

It indicates that further extensions to the request are required for the server to fulfill it.

The extension framework described by RFC 2774 is experimental and is not commonly used in modern HTTP applications.

### 🖆 Example

```http
HTTP/1.1 510 Not Extended
Content-Type: text/plain

Additional request extensions are required.
```

# 🗁 Important Considerations

* `510` is associated with an experimental HTTP extension framework.
* It is rarely encountered in modern web applications.
* It should not be used as a generic replacement for `400`, `501`, or `500`.
* Check the server's protocol requirements when encountering this response.

# 🗁 511 Network Authentication Required

The `511 Network Authentication Required` status code indicates that the client must authenticate to gain network access.

It is primarily intended for use by intercepting network infrastructure, such as captive portals in public Wi-Fi networks.

It is not intended to be generated by origin servers as a replacement for application-level authentication.

# 🗁 Common Use Cases

* Public Wi-Fi captive portals.
* Hotel network authentication.
* Airport Wi-Fi access.
* Guest network access.
* Network access control systems.

### 🖆 Example

```http
HTTP/1.1 511 Network Authentication Required
Content-Type: text/html

<html>
  <body>
    <h1>Network Authentication Required</h1>
    <p>Please authenticate to access this network.</p>
  </body>
</html>
```

# 🗁 Troubleshooting

* Check whether the network requires captive portal authentication.
* Open the network login page.
* Complete the required network access process.
* Verify Wi-Fi connectivity.
* Check network access control configuration.
* Contact the network administrator if authentication fails.

# 🗁 511 vs 401

| Status Code | Meaning | Authentication Layer |
|---|---|---|
| `401 Unauthorized` | The origin server requires valid authentication credentials. | Application or origin server |
| `511 Network Authentication Required` | Network access authentication is required. | Network infrastructure |

# 🗁 Comparison of Common 5xx Status Codes

| Status Code | Meaning | Typical Cause |
|---|---|---|
| `500` | Internal Server Error | Unexpected application failure |
| `501` | Not Implemented | Unsupported server functionality |
| `502` | Bad Gateway | Invalid upstream response |
| `503` | Service Unavailable | Temporary service unavailability |
| `504` | Gateway Timeout | Upstream response timeout |
| `505` | HTTP Version Not Supported | Unsupported HTTP version |
| `506` | Variant Also Negotiates | Content negotiation configuration error |
| `507` | Insufficient Storage | Storage capacity or quota problem |
| `508` | Loop Detected | Recursive processing loop |
| `510` | Not Extended | Required HTTP extensions are missing |
| `511` | Network Authentication Required | Network access authentication required |

# 🗁 Server Error Troubleshooting Workflow

```mermaid
flowchart TD
    A["Client Receives 5xx Response"] --> B["Identify Status Code"]
    B --> C{"Error Origin"}
    C -->|Application| D["Inspect Application Logs"]
    C -->|Proxy or Gateway| E["Inspect Proxy Logs"]
    C -->|Infrastructure| F["Inspect Server and Network Metrics"]
    D --> G["Check Code and Dependencies"]
    E --> H["Check Upstream Connectivity and Timeouts"]
    F --> I["Check CPU, Memory, Disk and Network"]
    G --> J["Identify Root Cause"]
    H --> J
    I --> J
    J --> K["Apply Corrective Action"]
    K --> L["Verify Recovery"]
    L --> M["Monitor Service"]
```

# 🗁 Diagnosing 5xx Errors in a Web Application

When a production application returns a `5xx` response, investigate the complete request path rather than assuming that the web server itself is responsible.

```mermaid
flowchart TD
    A["Incoming Request"] --> B["CDN or Edge Proxy"]
    B --> C["Load Balancer"]
    C --> D["Reverse Proxy"]
    D --> E["Backend Application"]
    E --> F["Database"]
    E --> G["External Services"]

    B -. "Edge failure" .-> H["5xx Response"]
    C -. "No healthy targets" .-> H
    D -. "Upstream failure" .-> H
    E -. "Unhandled exception" .-> H
    F -. "Database failure" .-> H
    G -. "Dependency failure" .-> H
```

# 🗁 Useful Linux Commands for Troubleshooting

```bash
# Check system uptime and load
uptime

# Check memory utilization
free -h

# Check CPU and process utilization
top

# Check filesystem capacity
df -h

# Check listening TCP and UDP sockets
sudo ss -tulnp

# Check application service status
sudo systemctl status my-app

# Follow application logs
sudo journalctl -u my-app -f

# View recent application logs
sudo journalctl -u my-app -n 100

# Check Nginx service status
sudo systemctl status nginx

# Validate Nginx configuration
sudo nginx -t

# Follow Nginx error logs
sudo tail -f /var/log/nginx/error.log

# Test application connectivity
curl -i http://127.0.0.1:3000

# Test public endpoint
curl -i https://example.com/api/health

# Inspect DNS resolution
getent hosts example.com

# Inspect network routes
ip route
```

# 🗁 Monitoring and Observability Best Practices

* Monitor the frequency and percentage of `5xx` responses.
* Track response latency, especially upstream response times.
* Collect application and infrastructure logs centrally.
* Use distributed tracing to follow requests across services.
* Monitor database availability and query performance.
* Track CPU, memory, disk, and network utilization.
* Configure health checks for backend services.
* Alert on sustained error-rate increases.
* Correlate failures with deployments and configuration changes.
* Maintain incident timelines and root-cause records.

### 🖆 Example: Monitoring HTTP 5xx Responses

A basic Prometheus query for the rate of HTTP 5xx responses, assuming the application exposes a counter named `http_requests_total` with a `status` label:

```promql
sum(
  rate(http_requests_total{status=~"5.."}[5m])
)
```

Percentage of HTTP 5xx responses:

```promql
100 *
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
clamp_min(
  sum(rate(http_requests_total[5m])),
  1
)
```

The metric name and labels depend on the application's instrumentation.

# 🗁 Best Practices for Handling 5xx Errors

* Use the most specific status code that accurately describes the failure.
* Use `500` for unexpected application errors.
* Use `502` when a gateway receives an invalid upstream response.
* Use `503` for temporary service unavailability.
* Use `504` when a gateway times out waiting for an upstream response.
* Keep internal stack traces out of public responses.
* Log detailed error information securely.
* Include correlation IDs for troubleshooting.
* Monitor backend health and infrastructure capacity.
* Configure reasonable timeouts across service boundaries.
* Implement graceful shutdown and recovery procedures.
* Use circuit breakers where appropriate for unreliable dependencies.
* Apply bounded retries with exponential backoff and jitter.
* Avoid retrying non-idempotent operations without idempotency protection.
* Test failure scenarios before production deployment.
* Document operational procedures for common server failures.

# 🗁 Retry Behavior and Idempotency

Not every `5xx` response should trigger an automatic retry.

A retry may be appropriate for temporary failures, but repeating a non-idempotent operation can cause duplicate side effects.

| Request Type | Retry Consideration |
|---|---|
| GET | Generally safe to retry when appropriate. |
| HEAD | Generally safe to retry when appropriate. |
| PUT | Defined as idempotent, but application behavior must still be verified. |
| DELETE | Defined as idempotent, but application behavior must still be verified. |
| POST | Not generally idempotent; use application-level idempotency protection when retrying. |
| PATCH | Depends on the operation and implementation. |

### 🖆 Example: Exponential Backoff

```javascript
async function retryRequest(request, maxRetries = 3) {
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      const response = await fetch(request);

      if (response.status < 500) {
        return response;
      }

      if (attempt === maxRetries) {
        return response;
      }
    } catch (error) {
      if (attempt === maxRetries) {
        throw error;
      }
    }

    const baseDelay = 1000;
    const exponentialDelay = baseDelay * (2 ** attempt);
    const jitter = Math.random() * 500;

    await new Promise(resolve => {
      setTimeout(resolve, exponentialDelay + jitter);
    });
  }
}
```

This is a simplified example. Production retry logic should consider request idempotency, `Retry-After`, total time budgets, cancellation, and which failures are appropriate to retry.

### 🖆 Example: Standardized Server Error Response

A consistent error format makes server failures easier to handle across frontend applications and API clients.

```json
{
  "type": "https://example.com/errors/internal-server-error",
  "title": "Internal Server Error",
  "status": 500,
  "detail": "The server encountered an unexpected condition.",
  "instance": "/api/users",
  "requestId": "req-123456"
}
```

This structure follows the general Problem Details model defined by RFC 9457, with an application-specific `requestId` extension.

# 🗁 Troubleshooting Checklist

| Problem | What to Check |
|---|---|
| `500` | Application exceptions, logs, database connections, and configuration |
| `501` | Server capabilities, unsupported functionality, and protocol support |
| `502` | Upstream availability, invalid responses, DNS, and proxy configuration |
| `503` | Service health, maintenance state, capacity, and dependencies |
| `504` | Backend latency, database queries, and gateway timeout settings |
| `505` | Supported HTTP versions and protocol configuration |
| `506` | Content negotiation and variant configuration |
| `507` | Disk space, storage quotas, and mounted volumes |
| `508` | Recursive processing and circular resource references |
| `510` | HTTP extension requirements and server compatibility |
| `511` | Captive portal and network authentication |

# 🗁 Official References

* [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [RFC 4918 – HTTP Extensions for Web Distributed Authoring and Versioning (WebDAV)](https://www.rfc-editor.org/rfc/rfc4918)
* [RFC 2774 – An HTTP Extension Framework](https://www.rfc-editor.org/rfc/rfc2774)
* [RFC 6585 – Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585)
* [RFC 9457 – Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
* [MDN – HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
* [IANA – HTTP Status Code Registry](https://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml)
* [Nginx Documentation](https://nginx.org/en/docs/)
* [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/)
