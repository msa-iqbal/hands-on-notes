# HTTP 1xx Informational Status Codes

HTTP `1xx` status codes are informational responses that indicate that a server has received the initial request information and that the communication process is continuing.

These responses are primarily used during protocol negotiation, request processing, and communication optimization. They do not normally represent the final result of an HTTP request.

# 🗁 Overview of 1xx Status Codes

| Status Code | Status Message | Description |
|---|---|---|
| 100 | Continue | The server received the request headers and the client may continue sending the request body. |
| 101 | Switching Protocols | The server agrees to switch to another communication protocol. |
| 102 | Processing | The server has received and is processing the request. |
| 103 | Early Hints | The server sends preliminary response headers before the final response. |

`102 Processing` is defined by WebDAV, while `103 Early Hints` is used to improve resource loading performance.

# 🗁 Characteristics of Informational Responses

* Informational responses belong to the `1xx` status-code category.
* They indicate that request processing or protocol negotiation is continuing.
* They are interim responses rather than final responses.
* A server may send one or more informational responses before the final response.
* They generally do not contain a response body.
* They are handled by HTTP clients, servers, proxies, and protocol implementations.
* Most application developers do not need to generate them manually.

# 🗁 100 Continue

<badge color="success">100 Continue</badge>

The `100 Continue` status code indicates that the server has received the request headers and is willing to receive the request body.

It is commonly used with the `Expect: 100-continue` request header.

This mechanism allows a client to check whether the server is willing to accept a potentially large request body before transmitting it.

# 🗁 How 100 Continue Works

1. The client sends the request headers with `Expect: 100-continue`.
2. The server evaluates the request headers.
3. If the server is willing to receive the body, it sends `100 Continue`.
4. The client sends the request body.
5. The server processes the complete request.
6. The server returns a final response, such as `200 OK` or `201 Created`.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: POST Headers + Expect: 100-continue
    S-->>C: 100 Continue
    C->>S: Request Body
    S->>S: Process Request
    S-->>C: 201 Created
```

# 🗁 Example: 100 Continue Request

Request headers:

```http
POST /api/upload HTTP/1.1
Host: example.com
Content-Type: application/json
Content-Length: 120000
Expect: 100-continue
```

Server interim response:

```http
HTTP/1.1 100 Continue
```

Client sends the request body after receiving the interim response:

```json
{
  "filename": "report.json",
  "description": "Monthly report upload"
}
```

Final server response:

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "message": "File uploaded successfully"
}
```

# 🗁 When to Use 100 Continue

Use `100 Continue` when:

* Uploading large files.
* Sending large HTTP request bodies.
* Uploading data to an API where the server may reject the request based on its headers.
* Reducing unnecessary data transmission when a request is likely to be rejected before its body is processed.

# 🗁 Important Considerations

* The client should send the `Expect: 100-continue` header to request this behavior.
* The server may reject the request without sending `100 Continue`.
* The client should not wait indefinitely for an interim response.
* Some clients and servers may implement this mechanism differently.
* It is not necessary for ordinary small requests.

# 🗁 101 Switching Protocols

<badge color="success">101 Switching Protocols</badge>

The `101 Switching Protocols` status code indicates that the server agrees to switch the communication protocol requested by the client.

It is commonly associated with the HTTP/1.1 protocol upgrade mechanism.

A typical use case is upgrading an HTTP connection to the WebSocket protocol.

# 🗁 How 101 Switching Protocols Works

1. The client sends an HTTP request containing the `Upgrade` header.
2. The client indicates the desired protocol.
3. The server evaluates the upgrade request.
4. If the server accepts, it returns `101 Switching Protocols`.
5. The connection continues using the negotiated protocol.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: HTTP Request + Upgrade: websocket
    S->>S: Validate Protocol Upgrade
    S-->>C: 101 Switching Protocols
    Note over C,S: Connection upgraded to WebSocket
    C->>S: WebSocket Message
    S-->>C: WebSocket Message
```

# 🗁 Example: WebSocket Upgrade Request

Client request:

```http
GET /chat HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

Server response:

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

After a successful upgrade, the connection uses the WebSocket protocol rather than ordinary HTTP request-response messaging.

# 🗁 Common Use Cases

* WebSocket connections.
* Real-time messaging applications.
* Live notifications.
* Collaborative applications.
* Browser-based multiplayer applications.
* Interactive dashboards.

# 🗁 Important Considerations

* `101` is associated with HTTP protocol switching.
* The server must support the requested protocol.
* The client and server must follow the relevant upgrade protocol.
* A successful WebSocket handshake does not guarantee that subsequent WebSocket communication will remain healthy.
* HTTP/2 and HTTP/3 do not use the HTTP/1.1 `Upgrade` mechanism in the same way. WebSockets over these versions use their respective extended connection mechanisms.

# 🗁 102 Processing

<badge color="success">102 Processing</badge>

The `102 Processing` status code is defined by the WebDAV extension.

It indicates that the server has received and is processing a request, but no final response is available yet.

It is useful for requests that may take a significant amount of time to complete.

# 🗁 How 102 Processing Works

1. The client sends a request to the server.
2. The server begins processing the request.
3. Processing takes longer than a normal request.
4. The server sends `102 Processing` to indicate that work is ongoing.
5. The server eventually returns the final response.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as WebDAV Server

    C->>S: Long-running WebDAV Request
    S->>S: Begin Processing
    S-->>C: 102 Processing
    S->>S: Continue Processing
    S-->>C: 207 Multi-Status
```

# 🗁 Example: 102 Processing Response

```http
HTTP/1.1 102 Processing
```

The server may later return a final response appropriate to the operation, such as:

```http
HTTP/1.1 207 Multi-Status
Content-Type: application/xml
```

# 🗁 Common Use Cases

* WebDAV operations.
* Long-running resource management requests.
* Complex file operations.
* Server-side processing that may exceed ordinary request-processing times.

# 🗁 Important Considerations

* `102 Processing` is defined by WebDAV, not by ordinary HTTP application workflows.
* It is an interim response, not a final success response.
* It does not provide a percentage or detailed processing progress.
* It should not be confused with `202 Accepted`.
* A client must still wait for the final response to determine the outcome.

# 🗁 103 Early Hints

<badge color="success">103 Early Hints</badge>

The `103 Early Hints` status code allows a server to send preliminary response headers before the final response is ready.

It is primarily used to help browsers discover and begin loading important resources earlier.

For example, a server can send `Link` headers that suggest resources the browser should preload or preconnect to.

# 🗁 How 103 Early Hints Works

1. The browser requests a webpage.
2. The server begins processing the request.
3. The server sends `103 Early Hints` with preliminary headers.
4. The browser may begin fetching suggested resources.
5. The server completes page generation.
6. The server sends the final response, such as `200 OK`.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    participant CDN as CDN

    B->>S: GET /index.html
    S-->>B: 103 Early Hints + Link Headers
    B->>CDN: Fetch Suggested CSS or Fonts
    S->>S: Generate HTML
    S-->>B: 200 OK + HTML
    B->>B: Render Page
```

# 🗁 Example: 103 Early Hints Response

```http
HTTP/1.1 103 Early Hints
Link: </styles.css>; rel=preload; as=style
Link: <https://cdn.example.com>; rel=preconnect

HTTP/1.1 200 OK
Content-Type: text/html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Example Website</title>
    <link rel="stylesheet" href="/styles.css">
</head>
<body>
    <h1>Welcome</h1>
</body>
</html>
```

# 🗁 Common Link Relations

The `Link` response header can communicate resource-loading hints.

| Relation | Purpose |
|---|---|
| `preload` | Fetch a resource that will be needed soon. |
| `preconnect` | Establish an early connection to another origin. |
| `dns-prefetch` | Resolve a domain name in advance. |

Example:

```http
HTTP/1.1 103 Early Hints
Link: </app.css>; rel=preload; as=style
Link: </app.js>; rel=preload; as=script
Link: <https://fonts.example.com>; rel=preconnect
```

# 🗁 Performance Benefits

* Allows browsers to discover critical resources earlier.
* Can reduce resource-loading delays.
* May improve page rendering performance.
* Can improve perceived page-load speed.
* Helps overlap resource fetching with server-side HTML generation.

# 🗁 Important Considerations

* `103 Early Hints` is an interim response.
* The final response still determines the actual request outcome.
* Browsers may ignore unsupported or unsuitable hints.
* Resource hints should be selected carefully to avoid unnecessary network requests.
* Cross-origin resource loading may require appropriate CORS and connection policies.
* Infrastructure such as reverse proxies and CDNs must support forwarding informational responses where applicable.
* Do not assume every browser or intermediary will process `103` identically.

# 🗁 Comparison of 1xx Status Codes

| Status | Primary Purpose | Common Scenario |
|---|---|---|
| `100 Continue` | Allows the client to send the request body. | Large file upload |
| `101 Switching Protocols` | Accepts a protocol upgrade. | WebSocket handshake |
| `102 Processing` | Indicates ongoing request processing. | WebDAV operation |
| `103 Early Hints` | Sends preliminary resource hints. | Web performance optimization |

# 🗁 1xx vs Other HTTP Status Categories

| Category | Meaning | Example |
|---|---|---|
| 1xx | Request processing is continuing. | `100 Continue` |
| 2xx | Request succeeded. | `200 OK` |
| 3xx | Additional action or redirection is required. | `301 Moved Permanently` |
| 4xx | Client request cannot be fulfilled. | `404 Not Found` |
| 5xx | Server failed to fulfill a valid request. | `500 Internal Server Error` |

# 🗁 Troubleshooting Informational Responses

| Situation | Possible Cause | Recommended Action |
|---|---|---|
| Upload client waits after sending headers | Client and server disagree about `100 Continue` handling. | Check client timeout and server behavior. |
| WebSocket connection fails | Upgrade headers or protocol negotiation are incorrect. | Inspect the handshake request and response. |
| Long-running WebDAV request appears stuck | Processing has not produced a final response. | Check server logs and operation duration. |
| Early Hints are not improving performance | Browser, CDN, or proxy does not process or forward the hints. | Verify infrastructure support and resource hints. |
| Unexpected informational responses appear | An intermediary or application is generating interim responses. | Inspect the full response sequence and server configuration. |

# 🗁 Inspecting Informational Responses with curl

Use `curl` to inspect HTTP response headers and protocol behavior.

```bash
# Display response headers
curl -I https://example.com

# Display the complete request and response exchange
curl -v https://example.com

# Display response headers and body
curl -i https://example.com

# Send a request with the Expect header
curl -v \
  -H "Expect: 100-continue" \
  -H "Content-Type: application/json" \
  --data '{"message":"Hello"}' \
  https://example.com/api/messages
```

The actual informational responses depend on server support and request handling. A server is not required to send `100 Continue` in every situation.

# 🗁 Best Practices

* Use `100 Continue` when handling potentially large request bodies and when the client-server workflow benefits from an initial acceptance check.
* Use `101 Switching Protocols` only when a supported protocol upgrade is negotiated.
* Use `102 Processing` only in appropriate WebDAV workflows.
* Use `103 Early Hints` to communicate useful resource-loading hints before the final response.
* Do not treat an informational response as the final result of an operation.
* Ensure clients and intermediaries handle interim responses correctly.
* Monitor final responses to determine whether a request actually succeeded.
* Avoid sending unnecessary early resource hints that increase network activity.
* Test protocol negotiation and informational responses across the actual production infrastructure.

# 🗁 Official References

* [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [RFC 9113 – HTTP/2](https://www.rfc-editor.org/rfc/rfc9113)
* [RFC 9114 – HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)
* [RFC 8297 – An HTTP Status Code for Indicating Hints](https://www.rfc-editor.org/rfc/rfc8297)
* [RFC 4918 – HTTP Extensions for Web Distributed Authoring and Versioning (WebDAV)](https://www.rfc-editor.org/rfc/rfc4918)
* [MDN – HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
