# cURL Request Body

An HTTP request body carries data from a client to a server. When using `curl`, you can send request bodies in several formats, including JSON, URL-encoded form data, plain text, XML, and binary data.

Request bodies are commonly used with HTTP methods such as:

* `POST` — Submit data or create a resource.
* `PUT` — Replace a resource.
* `PATCH` — Partially update a resource.
* `DELETE` — Some APIs accept a body for additional deletion instructions.

The body format must match the API's expected content type. The `Content-Type` header identifies the format being sent.

# 🗁 HTTP Request Structure

An HTTP request containing a body generally consists of a request line, headers, a blank line, and the body.

```text
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json
Accept: application/json
Content-Length: 42

{"name":"Alice","email":"alice@example.com"}
```

The components are:

| Component | Purpose |
|---|---|
| Request line | Specifies the method, path, and HTTP version |
| `Host` | Identifies the target host |
| `Content-Type` | Describes the request body format |
| `Accept` | Describes acceptable response formats |
| Blank line | Separates headers from the body |
| Request body | Contains the submitted data |

# 🗁 Request Body Workflow

```mermaid
flowchart TD
    A["Prepare request data"] --> B["Choose body format"]
    B --> C["Set Content-Type"]
    C --> D["Select HTTP method"]
    D --> E["Send request using curl"]
    E --> F["Server receives request"]
    F --> G["Server validates and processes data"]
    G --> H["Server returns response"]
    H --> I["Inspect response status and body"]
```

# 🗁 The `-d` and `--data` Options

The `-d` option sends data in an HTTP request body.

```bash
curl -d "name=Alice&email=alice@example.com" \
  https://example.com/api/users
```

Equivalent long option:

```bash
curl --data "name=Alice&email=alice@example.com" \
  https://example.com/api/users
```

When `-d` or `--data` is used without an explicit request method, cURL normally selects `POST`.

You can explicitly specify the method:

```bash
curl -X POST \
  -d "name=Alice" \
  https://example.com/api/users
```

For ordinary POST requests, `-X POST` is unnecessary when `-d` is already present.

Important characteristics:

* `-d` sends the supplied data as the request body.
* It does not automatically convert arbitrary data into JSON.
* It normally uses `application/x-www-form-urlencoded` when no content type is specified.
* It removes carriage returns, newlines, and null bytes from data read from a file when using `--data @file`.
* Multiple `-d` arguments are joined with `&`.

# 🗁 Sending JSON Data

JSON is one of the most common request body formats used by REST APIs.

Specify the JSON content type explicitly:

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"name":"Alice","email":"alice@example.com"}'
```

The request body is:

```json
{
  "name": "Alice",
  "email": "alice@example.com"
}
```

For a nested JSON object:

```bash
curl https://api.example.com/orders \
  -H "Content-Type: application/json" \
  -d '{
    "customer": {
      "name": "Alice",
      "email": "alice@example.com"
    },
    "items": [
      {
        "product_id": 101,
        "quantity": 2
      },
      {
        "product_id": 205,
        "quantity": 1
      }
    ],
    "status": "pending"
  }'
```

The JSON body can contain:

* Strings
* Numbers
* Booleans
* Null values
* Arrays
* Nested objects

Ensure that JSON strings use double quotes and that the complete JSON document is valid.

# 🗁 Sending JSON from a File

For larger JSON payloads, keeping the request body in a separate file is easier to maintain.

Create `user.json`:

```json
{
  "name": "Alice",
  "email": "alice@example.com",
  "role": "developer"
}
```

Send the file:

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d @user.json
```

The `@` prefix tells cURL to read the data from the specified file.

Use `--data-binary` when the file must be transmitted without the newline and carriage-return processing performed by `--data`:

```bash
curl https://api.example.com/users \
  -H "Content-Type: application/json" \
  --data-binary @user.json
```

This is useful when exact file contents matter.

# 🗁 Sending URL-Encoded Form Data

Traditional HTML forms commonly submit data using the `application/x-www-form-urlencoded` format.

Example:

```bash
curl -X POST https://example.com/login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=alice&password=secret"
```

The body contains key-value pairs:

```text
username=alice&password=secret
```

Use separate `-d` arguments for individual fields:

```bash
curl https://example.com/login \
  -d "username=alice" \
  -d "password=secret"
```

cURL joins these values using `&`.

For values containing spaces or special characters, use `--data-urlencode`:

```bash
curl https://example.com/search \
  --data-urlencode "query=web development" \
  --data-urlencode "category=programming"
```

This safely URL-encodes each supplied value.

You can also read a value from a file:

```bash
curl https://example.com/submit \
  --data-urlencode "description@description.txt"
```

The `name@filename` syntax reads the file contents and URL-encodes them as the value of the specified field.

# 🗁 Using `--data-urlencode`

The `--data-urlencode` option is designed for URL-encoded form data.

Common forms include:

| Syntax | Behavior |
|---|---|
| `name=value` | URL-encodes the value |
| `name@filename` | Reads a file and URL-encodes its contents as the value |
| `@filename` | Reads and URL-encodes the file contents |
| `=content` | URL-encodes the supplied content without a field name |

Examples:

```bash
curl https://example.com/search \
  --data-urlencode "query=hello world"
```

```bash
curl https://example.com/search \
  --data-urlencode "query=hello & goodbye"
```

Use this option when values contain spaces, ampersands, Unicode characters, or other characters that require encoding.

# 🗁 Sending Plain Text

Some APIs accept plain text request bodies.

```bash
curl -X POST https://api.example.com/messages \
  -H "Content-Type: text/plain" \
  --data "Hello from cURL"
```

You can also send text from a file:

```bash
curl https://api.example.com/messages \
  -H "Content-Type: text/plain" \
  --data-binary @message.txt
```

The `text/plain` content type tells the server that the body contains ordinary text rather than structured JSON or form data.

# 🗁 Sending XML Data

Some enterprise systems and SOAP-based services use XML request bodies.

Example XML document:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<user>
  <name>Alice</name>
  <email>alice@example.com</email>
</user>
```

Save the content as `user.xml`.

Send the XML file:

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/xml" \
  -H "Accept: application/xml" \
  --data-binary @user.xml
```

For SOAP services, the endpoint may require a specific SOAP content type and additional headers.

Example:

```bash
curl https://example.com/soap/service \
  -H "Content-Type: text/xml; charset=utf-8" \
  -H "SOAPAction: GetUser" \
  --data-binary @request.xml
```

Follow the service's documentation for the correct SOAP version, action header, and XML structure.

# 🗁 Sending Binary Data

Binary payloads include images, compressed files, and other data that should not be treated as ordinary text.

Use `--data-binary` to send a file without the text transformations associated with `--data`.

```bash
curl -X POST https://api.example.com/upload \
  -H "Content-Type: application/octet-stream" \
  --data-binary @document.bin
```

Another example using a binary image:

```bash
curl https://api.example.com/images \
  -H "Content-Type: image/png" \
  --data-binary @image.png
```

The endpoint must support the corresponding binary request format.

For standard multipart file uploads, use `-F` instead.

# 🗁 Sending Multipart Form Data

Multipart form data is commonly used when submitting files alongside ordinary form fields.

Use the `-F` or `--form` option:

```bash
curl -X POST https://api.example.com/upload \
  -F "username=alice" \
  -F "file=@document.pdf"
```

cURL automatically generates a multipart boundary and sets the appropriate `Content-Type` header.

A multipart request can contain multiple fields:

```bash
curl https://api.example.com/profile \
  -F "name=Alice" \
  -F "email=alice@example.com" \
  -F "avatar=@avatar.png"
```

Specify a filename and content type when needed:

```bash
curl https://api.example.com/upload \
  -F "file=@report.pdf;filename=annual-report.pdf;type=application/pdf"
```

Do not manually set a generic `Content-Type: multipart/form-data` header for ordinary `-F` requests. cURL needs to generate and include the matching boundary parameter.

# 🗁 Difference Between `-d`, `--data-binary`, and `-F`

These options serve different purposes.

| Option | Purpose | Typical use |
|---|---|---|
| `-d` | Sends request data with form-style defaults | JSON strings and URL-encoded data |
| `--data` | Long form of `-d` | Form submissions |
| `--data-binary` | Sends data without text-oriented newline processing | Exact file contents and binary payloads |
| `--data-urlencode` | URL-encodes submitted data | Search terms and form values |
| `-F` | Creates multipart form data | File uploads and mixed form fields |

Example comparison:

```bash
# JSON body
curl https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice"}'

# Exact file contents
curl https://api.example.com/import \
  --data-binary @data.json \
  -H "Content-Type: application/json"

# URL-encoded form
curl https://api.example.com/search \
  --data-urlencode "query=web development"

# Multipart upload
curl https://api.example.com/upload \
  -F "file=@document.pdf"
```

# 🗁 Combining Request Bodies with Authentication

APIs frequently require authentication when accepting data.

Bearer token example:

```bash
curl -X POST https://api.example.com/users \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice","email":"alice@example.com"}'
```

Basic authentication example:

```bash
curl -X POST https://api.example.com/users \
  -u "alice:YOUR_PASSWORD" \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice"}'
```

API key example:

```bash
curl -X POST https://api.example.com/users \
  -H "X-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice"}'
```

Use the authentication mechanism documented by the API.

# 🗁 Reading Request Data from Standard Input

cURL can read request data from standard input.

Use `@-` with `--data-binary`:

```bash
cat user.json | curl https://api.example.com/users \
  -H "Content-Type: application/json" \
  --data-binary @-
```

The `-` represents standard input.

This is useful when data is generated by another command.

For example, generate JSON with `jq`:

```bash
jq -n \
  --arg name "Alice" \
  --arg email "alice@example.com" \
  '{name: $name, email: $email}' |
curl https://api.example.com/users \
  -H "Content-Type: application/json" \
  --data-binary @-
```

This approach avoids manually constructing JSON strings and reduces quoting errors.

# 🗁 Generating JSON Dynamically

You can construct JSON payloads using shell variables.

```bash
NAME="Alice"
EMAIL="alice@example.com"

jq -n \
  --arg name "$NAME" \
  --arg email "$EMAIL" \
  '{name: $name, email: $email}' |
curl https://api.example.com/users \
  -H "Content-Type: application/json" \
  --data-binary @-
```

The `--arg` option safely passes shell values as JSON strings.

For numeric values, use `--argjson`:

```bash
AGE=30

jq -n \
  --arg name "Alice" \
  --argjson age "$AGE" \
  '{name: $name, age: $age}'
```

This produces a JSON number rather than a quoted string.

# 🗁 PUT and PATCH Request Bodies

The `PUT` method commonly replaces a resource representation.

```bash
curl -X PUT https://api.example.com/users/101 \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Alice",
    "email": "alice@example.com",
    "role": "administrator"
  }'
```

The `PATCH` method applies a partial modification.

```bash
curl -X PATCH https://api.example.com/users/101 \
  -H "Content-Type: application/json" \
  -d '{
    "role": "developer"
  }'
```

The exact semantics of `PATCH` depend on the API. Some APIs accept ordinary partial JSON objects, while others require a defined patch format such as JSON Patch or JSON Merge Patch.

JSON Patch example:

```bash
curl -X PATCH https://api.example.com/users/101 \
  -H "Content-Type: application/json-patch+json" \
  -d '[
    {
      "op": "replace",
      "path": "/role",
      "value": "developer"
    }
  ]'
```

JSON Merge Patch example:

```bash
curl -X PATCH https://api.example.com/users/101 \
  -H "Content-Type: application/merge-patch+json" \
  -d '{
    "role": "developer"
  }'
```

Use the patch format supported by the target API.

# 🗁 Using `-X` with Request Body Options

The `-X` or `--request` option explicitly sets the HTTP method string.

Examples:

```bash
curl -X POST https://api.example.com/users -d '{"name":"Alice"}'
```

```bash
curl -X PUT https://api.example.com/users/101 -d '{"name":"Alice"}'
```

```bash
curl -X PATCH https://api.example.com/users/101 -d '{"role":"developer"}'
```

Important distinction:

* `-d` normally selects POST when no method is explicitly specified.
* `-F` normally selects POST when no method is explicitly specified.
* `-X` changes the method string but does not itself configure the request body.
* `-X` does not automatically make a request behave according to the semantics of the selected method.
* For a method such as PUT, `-T` can be appropriate when uploading a file using the HTTP upload behavior.

For example, a file upload using PUT:

```bash
curl -T document.pdf \
  https://api.example.com/files/document.pdf
```

# 🗁 Inspecting the Request Body

Use verbose mode to inspect request headers and connection details:

```bash
curl -v https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice"}'
```

Verbose output may include:

```text
> POST /users HTTP/1.1
> Host: api.example.com
> Content-Type: application/json
> Content-Length: 16
>
* upload completely sent off: 16 bytes
```

Use `--trace-ascii` for a more detailed textual trace:

```bash
curl --trace-ascii - \
  https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice"}'
```

Tracing can expose request bodies, authentication headers, cookies, and other sensitive data. Avoid sharing trace output without reviewing and redacting it.

# 🗁 Inspecting Response Status and Body

Use `-i` to include response headers:

```bash
curl -i https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice"}'
```

Use `-w` to display the HTTP status code:

```bash
curl -sS -o response.json \
  -w "HTTP Status: %{http_code}\n" \
  https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice"}'
```

Display the response body:

```bash
cat response.json
```

For formatted JSON:

```bash
jq . response.json
```

To fail with a nonzero exit status for HTTP responses with status codes of 400 or higher:

```bash
curl --fail-with-body \
  https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice"}'
```

`--fail-with-body` preserves the response body while returning an error for HTTP status codes of 400 or higher.

# 🗁 Common Request Body Errors

| Error | Possible cause | Solution |
|---|---|---|
| `400 Bad Request` | Invalid or malformed payload | Validate the request body |
| `401 Unauthorized` | Missing or invalid credentials | Check authentication |
| `403 Forbidden` | Insufficient permissions | Verify account permissions |
| `404 Not Found` | Incorrect endpoint or resource | Check the URL |
| `405 Method Not Allowed` | Unsupported HTTP method | Use the documented method |
| `413 Content Too Large` | Request body exceeds server limit | Reduce payload size or check server limits |
| `415 Unsupported Media Type` | Incorrect `Content-Type` | Set the expected media type |
| `422 Unprocessable Content` | Payload format is valid but data fails validation | Inspect validation errors |
| `500 Internal Server Error` | Server-side processing failure | Inspect server logs and response details |

# 🗁 Troubleshooting Request Body Problems

**Invalid JSON**

Problem:

```bash
curl https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d "{'name':'Alice'}"
```

The payload uses single quotes around JSON keys and values, which is invalid JSON.

Solution:

```bash
curl https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice"}'
```

**Incorrect Content-Type**

Problem:

```bash
curl https://api.example.com/users \
  -d '{"name":"Alice"}'
```

The server may interpret the body as URL-encoded form data rather than JSON.

Solution:

```bash
curl https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice"}'
```

**Special characters in form values**

Problem:

```bash
curl https://api.example.com/search \
  -d "query=hello & goodbye"
```

The ampersand can be interpreted as a form field separator.

Solution:

```bash
curl https://api.example.com/search \
  --data-urlencode "query=hello & goodbye"
```

**Unexpected file contents**

Problem:

```bash
curl https://api.example.com/import \
  --data @data.json
```

The `--data` option applies text-oriented processing to file contents.

Solution:

```bash
curl https://api.example.com/import \
  --data-binary @data.json \
  -H "Content-Type: application/json"
```

**Multipart boundary errors**

Problem:

```bash
curl https://api.example.com/upload \
  -H "Content-Type: multipart/form-data" \
  -F "file=@document.pdf"
```

Manually setting the header can omit the boundary parameter generated by cURL.

Solution:

```bash
curl https://api.example.com/upload \
  -F "file=@document.pdf"
```

# 🗁 Practical API Workflows

**Create a user**

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{
    "name": "Alice",
    "email": "alice@example.com"
  }'
```

**Update a user**

```bash
curl -X PATCH https://api.example.com/users/101 \
  -H "Content-Type: application/json" \
  -d '{
    "email": "alice.new@example.com"
  }'
```

**Submit a contact form**

```bash
curl https://api.example.com/contact \
  --data-urlencode "name=Alice" \
  --data-urlencode "email=alice@example.com" \
  --data-urlencode "message=I need technical support."
```

**Upload a document**

```bash
curl https://api.example.com/documents \
  -F "title=Project Documentation" \
  -F "document=@project-documentation.pdf"
```

**Send a generated JSON payload**

```bash
jq -n \
  --arg name "Alice" \
  --arg department "Engineering" \
  '{
    name: $name,
    department: $department
  }' |
curl https://api.example.com/employees \
  -H "Content-Type: application/json" \
  --data-binary @-
```

# 🗁 Security Best Practices

* Use HTTPS when sending sensitive request data.
* Avoid placing passwords, API keys, or access tokens directly in shell history.
* Do not expose sensitive request bodies in shared logs or terminal recordings.
* Validate JSON and other structured payloads before sending them.
* Use `--data-binary` when exact file contents must be preserved.
* Use `--data-urlencode` for URL-encoded form values containing special characters.
* Allow cURL to generate multipart boundaries when using `-F`.
* Avoid logging credentials and personal information.
* Keep uploaded files within expected size limits.
* Validate file types and content on the server rather than trusting client-provided filenames or MIME types.
* Use temporary files with appropriate permissions when handling sensitive payloads.
* Never assume that a successful HTTP response means the server accepted every field exactly as intended; inspect the response.

# 🗁 Request Body Decision Flow

```mermaid
flowchart TD
    A["Need to send request data"] --> B{"What type of data?"}
    B -->|"JSON"| C["Use -d or --data-binary"]
    B -->|"URL-encoded fields"| D["Use --data or --data-urlencode"]
    B -->|"Files and form fields"| E["Use -F"]
    B -->|"Plain text"| F["Use --data or --data-binary"]
    B -->|"Exact binary contents"| G["Use --data-binary"]
    C --> H["Set appropriate Content-Type"]
    D --> H
    E --> I["Let cURL generate multipart boundary"]
    F --> H
    G --> H
    H --> J["Send request"]
    I --> J
    J --> K["Inspect HTTP response"]
```

# 🗁 Exercises

**Beginner**

* Send a POST request containing a JSON object with `name` and `email`.
* Create a `user.json` file and submit it using `-d @user.json`.
* Submit a URL-encoded login form with username and password fields.
* Send a plain-text message using `Content-Type: text/plain`.
* Inspect request headers using verbose mode.

**Intermediate**

* Generate JSON dynamically using `jq` and pipe it into cURL.
* Submit a form containing spaces, ampersands, and special characters.
* Upload a PDF file with an additional title field using multipart form data.
* Update a resource using PATCH with a partial JSON document.
* Send an XML document to an API endpoint.

**Advanced**

* Build a shell script that accepts user input and generates a JSON request body using `jq`.
* Send a binary file while preserving its exact contents.
* Compare `--data`, `--data-binary`, and `-F` by inspecting their request headers and bodies.
* Implement a request workflow that saves the response body and reports the HTTP status code.
* Create a reusable cURL command that reads its JSON payload from standard input.

# 🗁 References

* [curl Manual — `--data`](https://curl.se/docs/manpage.html#-d)
* [curl Manual — `--data-binary`](https://curl.se/docs/manpage.html#--data-binary)
* [curl Manual — `--data-urlencode`](https://curl.se/docs/manpage.html#--data-urlencode)
* [curl Manual — `--form`](https://curl.se/docs/manpage.html#-F)
* [curl Manual — `--request`](https://curl.se/docs/manpage.html#-X)
* [MDN — HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages)
* [MDN — Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Type)
* [JSON Specification — RFC 8259](https://www.rfc-editor.org/rfc/rfc8259)
