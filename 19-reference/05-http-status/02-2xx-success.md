# HTTP 2xx Success Status Codes

HTTP `2xx` status codes indicate that a client's request was successfully received, understood, and accepted or processed by the server.

These responses are commonly used in web applications, REST APIs, file transfers, authentication workflows, and resource management operations.

A successful response does not always mean that the server returns a response body. Some status codes indicate successful processing without content, while others indicate that processing has been accepted but is not yet complete.

# 🗁 Overview of 2xx Status Codes

| Status Code | Status Message | Description |
|---|---|---|
| 200 | OK | The request succeeded. |
| 201 | Created | The request succeeded and resulted in the creation of one or more resources. |
| 202 | Accepted | The request has been accepted for processing, but processing may not be complete. |
| 203 | Non-Authoritative Information | The request succeeded, but the returned metadata may have been modified by a transforming proxy. |
| 204 | No Content | The request succeeded, and there is no additional response content. |
| 205 | Reset Content | The request succeeded, and the client should reset the document view that caused the request. |
| 206 | Partial Content | The server successfully returned one or more requested portions of a resource. |
| 207 | Multi-Status | Provides information about multiple independent operations or resources. |
| 208 | Already Reported | Indicates that members of a WebDAV binding have already been enumerated in a previous response. |
| 226 | IM Used | The server fulfilled a GET request using instance manipulations. |

`207` and `208` are defined by WebDAV. `226` is defined by the Delta Encoding extension.

# 🗁 Characteristics of Successful Responses

* All `2xx` status codes indicate successful handling of the request at the HTTP level.
* The response body may or may not be present.
* The status code should accurately describe the result of the requested operation.
* Different `2xx` codes communicate different success conditions.
* Clients should inspect both the status code and response headers.
* API responses should use consistent status-code conventions.
* A successful HTTP response does not necessarily guarantee that every business-level operation completed as expected.

# 🗁 200 OK

<badge color="success">200 OK</badge>

The `200 OK` status code indicates that the request succeeded.

It is one of the most frequently used HTTP status codes and is commonly returned when retrieving resources or completing operations that return a representation.

# 🗁 Common Use Cases

* Retrieving user information.
* Fetching product details.
* Loading dashboard data.
* Searching database records.
* Successfully processing an API request with a response body.
* Returning the result of a completed operation.

### 🖆 Example: GET Request

Request:

```http
GET /api/users/101 HTTP/1.1
Host: example.com
Accept: application/json
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 101,
  "name": "John Doe",
  "email": "john@example.com",
  "active": true
}
```

### 🖆 Example: JavaScript Fetch API

```javascript
async function getUser(userId) {
  const response = await fetch(`/api/users/${userId}`);

  if (!response.ok) {
    throw new Error(`Request failed: ${response.status}`);
  }

  return response.json();
}

getUser(101)
  .then(user => console.log(user))
  .catch(error => console.error(error));
```

# 🗁 Important Considerations

* `200 OK` is appropriate for successful requests that return a representation.
* It can be used for GET, POST, PUT, PATCH, and other methods where the operation's semantics permit it.
* A successful DELETE operation may return `200 OK` when a response representation is provided.
* Use `204 No Content` when successful processing produces no response content.
* Do not return `200 OK` for an operation that has only been accepted for asynchronous processing.

# 🗁 201 Created

<badge color="success">201 Created</badge>

The `201 Created` status code indicates that a request has successfully created one or more resources.

It is commonly used in REST APIs after successfully creating a database record, user account, product, order, or other application resource.

The response may include a `Location` header identifying the newly created resource.

# 🗁 Common Use Cases

* Creating a new user.
* Registering a new account.
* Creating a product.
* Submitting a new order.
* Uploading a file that creates a resource.
* Creating a database record through an API.

### 🖆 Example: Resource Creation

Request:

```http
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json

{
  "name": "Jane Doe",
  "email": "jane@example.com"
}
```

Response:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/users/102

{
  "id": 102,
  "name": "Jane Doe",
  "email": "jane@example.com"
}
```

### 🖆 Example: Express.js

```javascript
import express from "express";

const app = express();

app.use(express.json());

app.post("/api/users", async (req, res) => {
  const { name, email } = req.body;

  if (!name || !email) {
    return res.status(400).json({
      error: "Name and email are required"
    });
  }

  // Illustrative resource creation.
  const user = {
    id: 102,
    name,
    email
  };

  return res
    .location(`/api/users/${user.id}`)
    .status(201)
    .json(user);
});

app.listen(3000);
```

# 🗁 Important Considerations

* Use `201 Created` when the request successfully creates a resource.
* Include a `Location` header when it is useful to identify the created resource.
* A response body can contain the representation of the newly created resource.
* Do not use `201 Created` merely because a request was received.
* Use `202 Accepted` when processing has been accepted but is not yet complete.

# 🗁 202 Accepted

<badge color="success">202 Accepted</badge>

The `202 Accepted` status code indicates that the server has accepted a request for processing, but processing has not necessarily been completed.

It is commonly used for asynchronous operations where the server places a task in a queue or delegates it to a background worker.

Unlike `200 OK`, `202 Accepted` does not guarantee that the requested operation will eventually succeed.

# 🗁 Common Use Cases

* Background file processing.
* Video transcoding.
* Large data imports.
* Email delivery jobs.
* Report generation.
* Bulk database operations.
* Long-running administrative tasks.

# 🗁 Asynchronous Processing Workflow

```mermaid
sequenceDiagram
    participant C as Client
    participant API as API Server
    participant Q as Job Queue
    participant W as Worker
    participant DB as Database

    C->>API: Submit Processing Request
    API->>Q: Enqueue Job
    API-->>C: 202 Accepted + Job ID
    Q->>W: Deliver Job
    W->>DB: Process and Store Result
    DB-->>W: Operation Completed
    C->>API: Check Job Status
    API-->>C: 200 OK + Job Status
```

### 🖆 Example: Accepting a Background Job

Request:

```http
POST /api/reports HTTP/1.1
Host: example.com
Content-Type: application/json

{
  "reportType": "monthly",
  "month": "2026-11"
}
```

Response:

```http
HTTP/1.1 202 Accepted
Content-Type: application/json
Location: /api/jobs/job-123

{
  "jobId": "job-123",
  "status": "queued",
  "message": "Report generation has been accepted."
}
```

The client can check the processing status:

```http
GET /api/jobs/job-123 HTTP/1.1
Host: example.com
```

Example response while processing:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "jobId": "job-123",
  "status": "processing"
}
```

Example response after completion:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "jobId": "job-123",
  "status": "completed",
  "downloadUrl": "/api/reports/monthly-2026-11.pdf"
}
```

# 🗁 Important Considerations

* `202 Accepted` does not guarantee eventual completion.
* Provide a way for clients to check job status when appropriate.
* Use a job identifier to track asynchronous work.
* Consider providing a `Location` header for the status resource.
* Implement retry and failure-handling mechanisms.
* Avoid treating an accepted background job as a completed operation.

# 🗁 203 Non-Authoritative Information

<badge color="success">203 Non-Authoritative Information</badge>

The `203 Non-Authoritative Information` status code indicates that the request succeeded, but the response metadata may have been modified by a transforming proxy.

The information received by the client may not exactly represent the original metadata provided by the origin server.

# 🗁 Common Use Cases

* Responses modified by an intermediary proxy.
* Systems that transform response metadata.
* Specialized proxy-based content delivery environments.

### 🖆 Example

```http
HTTP/1.1 203 Non-Authoritative Information
Content-Type: application/json

{
  "message": "Request processed successfully",
  "source": "transformed response"
}
```

# 🗁 Important Considerations

* `203` is not commonly used in ordinary web application development.
* It indicates successful request handling.
* It communicates that the response metadata may have been modified by a transforming intermediary.
* It should not be confused with `200 OK`.
* Most application developers can rely on their HTTP infrastructure to handle this status where applicable.

# 🗁 204 No Content

<badge color="success">204 No Content</badge>

The `204 No Content` status code indicates that the request was successfully processed, but the server has no additional response content to send.

It is commonly used for operations that succeed without needing to return a representation.

# 🗁 Common Use Cases

* Successfully deleting a resource.
* Updating a resource when the client does not need the updated representation.
* Saving application settings.
* Processing a request that requires no response body.
* Completing an action where returning data would be unnecessary.

### 🖆 Example: DELETE Request

Request:

```http
DELETE /api/users/101 HTTP/1.1
Host: example.com
```

Response:

```http
HTTP/1.1 204 No Content
```

### 🖆 Example: Express.js

```javascript
app.delete("/api/users/:id", async (req, res) => {
  const { id } = req.params;

  // Illustrative deletion operation.
  await deleteUserById(id);

  return res.status(204).end();
});
```

# 🗁 Important Considerations

* A `204` response must not contain response content.
* Do not send JSON or HTML response bodies with `204`.
* Clients should treat the operation as successfully completed.
* Use `200 OK` when a response representation is needed.
* Use `202 Accepted` when processing is still pending.

# 🗁 205 Reset Content

<badge color="success">205 Reset Content</badge>

The `205 Reset Content` status code indicates that the request has been successfully processed and the client should reset the document view that caused the request.

It is intended to tell the user agent to reset the relevant input or form state.

# 🗁 Common Use Cases

* Resetting a submitted form.
* Clearing input fields after a successful operation.
* Resetting a document view in specialized client applications.
* Workflows where the user agent should return the current document view to its initial state.

### 🖆 Example

Request:

```http
POST /api/forms/submit HTTP/1.1
Host: example.com
Content-Type: application/json

{
  "name": "John Doe",
  "message": "Request submitted"
}
```

Response:

```http
HTTP/1.1 205 Reset Content
```

# 🗁 Important Considerations

* `205` is a successful response.
* It communicates a reset instruction to the user agent.
* A `205` response must not contain response content.
* Browser and application behavior should be tested for the intended form-reset workflow.
* It is less commonly used than `200` and `204`.

# 🗁 206 Partial Content

<badge color="success">206 Partial Content</badge>

The `206 Partial Content` status code indicates that the server has successfully fulfilled a range request and is returning one or more portions of a resource rather than the complete representation.

It is commonly used for large file downloads, video streaming, and resumable downloads.

# 🗁 Common Use Cases

* Downloading large files in chunks.
* Resuming interrupted downloads.
* Streaming audio and video.
* Loading specific portions of a document.
* Supporting HTTP range requests.

# 🗁 How Range Requests Work

1. The client requests a resource.
2. The client includes a `Range` header specifying the desired byte range.
3. The server evaluates whether it can serve the requested range.
4. The server returns `206 Partial Content` when the range is successfully fulfilled.
5. The client receives the requested portion of the resource.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: GET /video.mp4 + Range: bytes=0-999
    S->>S: Validate Requested Range
    S-->>C: 206 Partial Content
    Note over C,S: Returns bytes 0 through 999
    C->>C: Store Received Data
    C->>S: Request Next Range
    S-->>C: 206 Partial Content
    C->>C: Assemble Downloaded Data
```

### 🖆 Example: Range Request

Client request:

```http
GET /files/report.pdf HTTP/1.1
Host: example.com
Range: bytes=0-999
```

Server response:

```http
HTTP/1.1 206 Partial Content
Content-Type: application/pdf
Content-Range: bytes 0-999/5000
Content-Length: 1000
Accept-Ranges: bytes
```

The response indicates that the server returned bytes `0` through `999` of a resource containing `5000` bytes.

# 🗁 Multiple Byte Ranges

A client may request multiple non-contiguous portions of a resource.

Example:

```http
GET /files/report.pdf HTTP/1.1
Host: example.com
Range: bytes=0-99,200-299
```

The server may return a `206 Partial Content` response using the `multipart/byteranges` media type.

Example response structure:

```http
HTTP/1.1 206 Partial Content
Content-Type: multipart/byteranges; boundary=example-boundary

--example-boundary
Content-Type: application/pdf
Content-Range: bytes 0-99/5000

[First requested byte range]

--example-boundary
Content-Type: application/pdf
Content-Range: bytes 200-299/5000

[Second requested byte range]

--example-boundary--
```

# 🗁 Important Related Headers

| Header | Purpose |
|---|---|
| `Range` | Specifies the requested portion of a resource. |
| `Content-Range` | Identifies the range returned and the complete resource length. |
| `Accept-Ranges` | Indicates which range units the server supports. |
| `If-Range` | Requests a range only if the resource still matches a validator. |
| `Content-Length` | Specifies the response content length. |

# 🗁 Important Considerations

* A `206` response is associated with range requests.
* The server may ignore a range request and return `200 OK` with the complete representation.
* An unsatisfiable range can result in `416 Range Not Satisfiable`.
* Use validators such as entity tags when implementing reliable resumable downloads.
* Correctly handle partial responses before assembling downloaded files.

# 🗁 207 Multi-Status

<badge color="success">207 Multi-Status</badge>

The `207 Multi-Status` status code is defined by WebDAV.

It indicates that the response contains information about multiple independent operations or resources.

Instead of representing the result of only one operation, the response body describes the status of individual resources.

# 🗁 Common Use Cases

* WebDAV resource operations.
* Batch operations involving multiple resources.
* Multi-resource property retrieval.
* Operations where different resources produce different results.

### 🖆 Example

```http
HTTP/1.1 207 Multi-Status
Content-Type: application/xml

<?xml version="1.0" encoding="utf-8"?>
<d:multistatus xmlns:d="DAV:">
  <d:response>
    <d:href>/documents/report.pdf</d:href>
    <d:status>HTTP/1.1 200 OK</d:status>
  </d:response>
  <d:response>
    <d:href>/documents/archive.pdf</d:href>
    <d:status>HTTP/1.1 404 Not Found</d:status>
  </d:response>
</d:multistatus>
```

# 🗁 Important Considerations

* `207` is primarily associated with WebDAV.
* The response body contains individual operation results.
* The overall response does not mean every individual operation succeeded.
* Clients must inspect the individual status entries.
* Do not use it as a generic replacement for ordinary REST API batch responses without defining appropriate application semantics.

# 🗁 208 Already Reported

<badge color="success">208 Already Reported</badge>

The `208 Already Reported` status code is defined by WebDAV.

It is used inside a `207 Multi-Status` response to indicate that a member of a WebDAV binding has already been enumerated in a previous part of the response.

It helps prevent repeated enumeration when resources have multiple bindings.

# 🗁 Common Use Cases

* WebDAV collection traversal.
* Resources with multiple bindings.
* Avoiding duplicate resource enumeration in multi-status responses.

### 🖆 Example

```http
HTTP/1.1 207 Multi-Status
Content-Type: application/xml

<?xml version="1.0" encoding="utf-8"?>
<d:multistatus xmlns:d="DAV:">
  <d:response>
    <d:href>/collection/resource-a</d:href>
    <d:status>HTTP/1.1 200 OK</d:status>
  </d:response>
  <d:response>
    <d:href>/collection/resource-b</d:href>
    <d:status>HTTP/1.1 208 Already Reported</d:status>
  </d:response>
</d:multistatus>
```

# 🗁 Important Considerations

* `208` is a specialized WebDAV status code.
* It is used within a `207 Multi-Status` response.
* It helps prevent duplicate reporting of already enumerated members.
* It is not commonly used in ordinary web application APIs.

# 🗁 226 IM Used

<badge color="success">226 IM Used</badge>

The `226 IM Used` status code is defined by the HTTP Delta Encoding extension.

It indicates that the server has successfully fulfilled a GET request and that the response represents the result of applying one or more instance manipulations to the current instance.

It can support efficient transfer of changes rather than repeatedly transmitting an entire resource.

# 🗁 Common Use Cases

* Delta encoding.
* Specialized HTTP caching systems.
* Transferring modified representations.
* Reducing data transfer for resources with incremental changes.

### 🖆 Example

A request may negotiate delta encoding using an `A-IM` header.

```http
GET /documents/report HTTP/1.1
Host: example.com
A-IM: vcdiff
```

A successful response may use:

```http
HTTP/1.1 226 IM Used
IM: vcdiff
Content-Type: application/vnd.example.delta
```

The actual response representation contains the negotiated delta data.

# 🗁 Important Considerations

* `226` is defined by RFC 3229.
* It is associated with instance manipulation and delta encoding.
* Client and server must support the negotiated transformation.
* It is not a general-purpose success status for ordinary API operations.
* Implementations must correctly interpret the transformation metadata and response content.

# 🗁 Comparison of Common 2xx Status Codes

| Status Code | Meaning | Typical Use |
|---|---|---|
| `200 OK` | Request succeeded. | Retrieve resource |
| `201 Created` | Resource created. | Create user or product |
| `202 Accepted` | Request accepted for processing. | Background job |
| `204 No Content` | Request succeeded without response content. | Delete resource |
| `205 Reset Content` | Request succeeded; client should reset the view. | Reset form |
| `206 Partial Content` | Partial resource returned. | File download |
| `207 Multi-Status` | Multiple resource results returned. | WebDAV |
| `208 Already Reported` | Resource already enumerated. | WebDAV binding traversal |
| `226 IM Used` | Instance manipulation applied. | Delta encoding |

# 🗁 Choosing the Correct 2xx Status Code

```mermaid
flowchart TD
    A["Request Successfully Handled"] --> B{"Was a resource created?"}
    B -->|Yes| C["201 Created"]
    B -->|No| D{"Is processing still pending?"}
    D -->|Yes| E["202 Accepted"]
    D -->|No| F{"Should the client receive a response body?"}
    F -->|Yes| G["200 OK"]
    F -->|No| H{"Should the client reset its view?"}
    H -->|Yes| I["205 Reset Content"]
    H -->|No| J{"Is the response partial?"}
    J -->|Yes| K["206 Partial Content"]
    J -->|No| L["204 No Content"]
```

This is a practical selection guide, not a complete replacement for the semantics of each HTTP method and status code.

# 🗁 Common Mistakes

| Mistake | Why It Is Incorrect | Better Approach |
|---|---|---|
| Returning `200` after every successful operation | It hides important differences between operation outcomes. | Choose the status code that describes the result. |
| Returning `201` for every POST request | Not every POST operation creates a resource. | Use `201` only when the operation creates a resource. |
| Returning `200` for a pending background task | It can incorrectly suggest that processing is complete. | Use `202 Accepted`. |
| Returning JSON with `204` | A `204` response must not contain response content. | Use `200` if a body is required. |
| Treating `202` as guaranteed success | Acceptance does not guarantee eventual completion. | Provide job-status tracking. |
| Ignoring `206` response ranges | Partial content cannot always be treated as a complete file. | Validate and assemble the requested ranges. |
| Using WebDAV codes in ordinary APIs without a defined contract | Clients may not understand their specialized semantics. | Use standard application response patterns. |

# 🗁 Best Practices

* Use `200 OK` for successful operations that return a representation.
* Use `201 Created` when a request creates a resource.
* Provide a `Location` header when appropriate after resource creation.
* Use `202 Accepted` for asynchronous operations that have not completed.
* Provide a job identifier or status endpoint for long-running tasks.
* Use `204 No Content` when no response body is required.
* Never include response content in a `204` or `205` response.
* Use `206 Partial Content` for successfully fulfilled range requests.
* Validate `Content-Range` values when implementing partial downloads.
* Handle individual results when working with `207 Multi-Status`.
* Use specialized status codes only when their protocol semantics apply.
* Maintain consistent response conventions across API endpoints.
* Document response status codes in API specifications such as OpenAPI.
* Test both successful and unsuccessful outcomes for every important endpoint.

# 🗁 Testing 2xx Responses with curl

```bash
# Retrieve a resource
curl -i https://example.com/api/users/101

# Create a resource
curl -i -X POST https://example.com/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","email":"jane@example.com"}'

# Update a resource
curl -i -X PUT https://example.com/api/users/101 \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Smith","email":"jane@example.com"}'

# Delete a resource
curl -i -X DELETE https://example.com/api/users/101

# Request a partial resource
curl -i \
  -H "Range: bytes=0-999" \
  https://example.com/files/report.pdf
```

The returned status codes depend on the endpoint implementation, resource state, permissions, and server behavior.

# 🗁 Official References

* [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [RFC 9111 – HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
* [RFC 4918 – HTTP Extensions for Web Distributed Authoring and Versioning (WebDAV)](https://www.rfc-editor.org/rfc/rfc4918)
* [RFC 3229 – Delta Encoding in HTTP](https://www.rfc-editor.org/rfc/rfc3229)
* [MDN – HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
* [IANA – HTTP Status Code Registry](https://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml)
