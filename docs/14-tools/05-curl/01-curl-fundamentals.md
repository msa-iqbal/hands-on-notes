# cURL Fundamentals

cURL is a command-line tool used to transfer data between systems using URLs. It supports multiple network protocols and is commonly used for testing HTTP APIs, downloading files, uploading data, inspecting server responses, and automating network operations.

The name cURL stands for **Client URL**. It is built on `libcurl`, a cross-platform library that provides network transfer capabilities to applications.

cURL is particularly useful for developers because it allows direct interaction with HTTP services without requiring a browser or graphical API client.

### 🖆 What Is cURL?

cURL is a command-line HTTP client and data-transfer utility.

It can:

* Send HTTP requests to web servers and APIs.
* Retrieve HTML, JSON, XML, and other response formats.
* Submit form data.
* Upload and download files.
* Send custom HTTP headers.
* Handle authentication.
* Manage cookies and sessions.
* Configure proxies and TLS certificates.
* Follow HTTP redirects.
* Inspect request and response details.
* Automate network operations through shell scripts.

Example:

```bash
curl https://example.com
```

This sends an HTTP GET request to `example.com` and displays the response body in the terminal.

### 🖆 cURL vs libcurl

cURL and libcurl are related but serve different purposes.

| Component | Description |
|---|---|
| cURL | Command-line application for transferring data |
| libcurl | Library that provides network-transfer functionality |
| curl command | Executable used from a terminal |
| libcurl API | Programming interface used by applications |

Applications written in languages such as C, C++, PHP, Python, and others can use libcurl directly or through language bindings.

### 🖆 Supported Protocols

cURL supports many protocols. Availability can depend on how the installed version was compiled.

Common protocols include:

| Protocol | Purpose |
|---|---|
| HTTP | Web communication |
| HTTPS | Encrypted HTTP communication |
| FTP | File transfer |
| FTPS | FTP over TLS |
| SFTP | SSH-based file transfer |
| SCP | Secure file copying |
| SMTP | Email submission |
| IMAP | Email retrieval |
| POP3 | Email retrieval |
| LDAP | Directory services |
| MQTT | Lightweight messaging |
| SMB | Network file sharing |
| FILE | Local file access |

For most web development workflows, HTTP and HTTPS are the primary protocols.

Check supported protocols:

```bash
curl --version
```

The output includes the installed version, supported features, TLS backend, and available protocols.

# 🗁 Installing cURL

### 🖆 Ubuntu and Debian

Update package information:

```bash
sudo apt update
```

Install cURL:

```bash
sudo apt install curl
```

Verify installation:

```bash
curl --version
```

Check the executable location:

```bash
which curl
```

Display the installed package version:

```bash
apt policy curl
```

### 🖆 Fedora

```bash
sudo dnf install curl
```

### 🖆 Arch Linux

```bash
sudo pacman -S curl
```

### 🖆 macOS

Check whether cURL is installed:

```bash
curl --version
```

Install or update using Homebrew:

```bash
brew install curl
```

### 🖆 Windows

Recent Windows versions include cURL.

Check availability in PowerShell:

```powershell
curl.exe --version
```

If necessary, install cURL using Windows Package Manager:

```powershell
winget install curl.curl
```

Use `curl.exe` in PowerShell when you specifically need the cURL executable. In some PowerShell versions, `curl` may resolve to a PowerShell alias instead.

# 🗁 Understanding the Basic Syntax

The general cURL syntax is:

```bash
curl [options] [URL]
```

Where:

* `curl` executes the transfer utility.
* `options` configure the request or transfer behavior.
* `URL` specifies the destination resource.

Basic example:

```bash
curl https://api.example.com/users
```

A request with multiple options:

```bash
curl --request GET \
  --header "Accept: application/json" \
  --include \
  https://api.example.com/users
```

This command:

* Uses the GET method.
* Requests a JSON response.
* Displays response headers.
* Displays the response body.

### 🖆 Frequently Used Options

| Option | Long Form | Description |
|---|---|---|
| `-X` | `--request` | Specifies the HTTP method |
| `-H` | `--header` | Adds an HTTP header |
| `-d` | `--data` | Sends request data |
| `-F` | `--form` | Sends multipart form data |
| `-i` | `--include` | Includes response headers |
| `-I` | `--head` | Sends a HEAD request |
| `-v` | `--verbose` | Displays detailed transfer information |
| `-s` | `--silent` | Suppresses progress and error messages |
| `-S` | `--show-error` | Displays errors when used with silent mode |
| `-L` | `--location` | Follows HTTP redirects |
| `-o` | `--output` | Writes response data to a file |
| `-O` | `--remote-name` | Saves using the remote filename |
| `-u` | `--user` | Supplies server authentication credentials |
| `-b` | `--cookie` | Sends cookies |
| `-c` | `--cookie-jar` | Saves received cookies |
| `-A` | `--user-agent` | Sets the User-Agent header |
| `-x` | `--proxy` | Configures a proxy |
| `-k` | `--insecure` | Disables TLS certificate verification |

Avoid using `--insecure` in production workflows because it disables an important security check.

# 🗁 Understanding the HTTP Request Lifecycle

When cURL communicates with an HTTP server, it follows a request-response process.

```mermaid
sequenceDiagram
    participant CLI as cURL CLI
    participant DNS as DNS Resolver
    participant Server as Web Server
    participant App as Application
    CLI->>DNS: Resolve hostname
    DNS-->>CLI: Return IP address
    CLI->>Server: Establish connection
    CLI->>Server: Send HTTP request
    Server->>App: Forward request
    App-->>Server: Generate response
    Server-->>CLI: Return HTTP response
    CLI->>CLI: Process and display response
```

The main stages are:

* **URL parsing:** cURL identifies the scheme, hostname, port, path, and query parameters.
* **DNS resolution:** The hostname is resolved to an IP address when necessary.
* **Connection establishment:** cURL establishes a network connection.
* **TLS negotiation:** For HTTPS, the client and server negotiate an encrypted connection.
* **Request transmission:** cURL sends the HTTP method, headers, and optional body.
* **Server processing:** The server or application processes the request.
* **Response reception:** cURL receives the status code, headers, and response body.
* **Output handling:** The response is displayed or saved according to the selected options.

# 🗁 Making Your First HTTP Requests

### 🖆 Basic GET Request

A GET request retrieves a resource from a server.

```bash
curl https://jsonplaceholder.typicode.com/posts/1
```

Example JSON response:

```json
{
  "userId": 1,
  "id": 1,
  "title": "Sample post title",
  "body": "This is an example response body."
}
```

The actual response is generated by the remote API.

### 🖆 Display Response Headers

Use `-i` to display response headers and the response body:

```bash
curl -i https://example.com
```

Use `-I` to request only response headers:

```bash
curl -I https://example.com
```

These options serve different purposes:

* `-i` includes headers in the output of the normal transfer.
* `-I` performs a HEAD request and retrieves headers without the response body.

### 🖆 Display Detailed Request Information

Use verbose mode:

```bash
curl -v https://example.com
```

Verbose output can show:

* DNS and connection details.
* TLS negotiation information.
* Outgoing request headers.
* Incoming response headers.
* Connection and transfer details.

Verbose output is useful when diagnosing API and connectivity problems. Review it before sharing because it may contain sensitive information.

### 🖆 Follow Redirects

Some servers redirect requests to another URL.

```bash
curl -L http://example.com
```

The `-L` option tells cURL to follow supported HTTP redirects.

Inspect redirect behavior:

```bash
curl -v -L http://example.com
```

### 🖆 Save the Response to a File

Use `-o` to specify a local filename:

```bash
curl -o response.html https://example.com
```

Use `-O` to save the resource using its remote filename:

```bash
curl -O https://example.com/archive.zip
```

# 🗁 Understanding HTTP Methods

HTTP methods describe the intended operation for a resource.

| Method | Typical Purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Submit data or create a resource |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |
| HEAD | Retrieve response headers |
| OPTIONS | Discover supported communication options |

Examples:

```bash
curl https://api.example.com/users
```

```bash
curl -X POST https://api.example.com/users
```

```bash
curl -X PUT https://api.example.com/users/1
```

```bash
curl -X PATCH https://api.example.com/users/1
```

```bash
curl -X DELETE https://api.example.com/users/1
```

The correct HTTP method depends on the API contract. Sending a method does not guarantee that the server supports it.

# 🗁 Understanding HTTP Status Codes

An HTTP response contains a status code indicating the result of the request.

| Status Code | Meaning |
|---|---|
| `200 OK` | Request succeeded |
| `201 Created` | Resource created |
| `202 Accepted` | Request accepted for processing |
| `204 No Content` | Request succeeded without a response body |
| `301 Moved Permanently` | Resource permanently redirected |
| `302 Found` | Temporary redirect |
| `304 Not Modified` | Cached representation remains valid |
| `400 Bad Request` | Invalid request |
| `401 Unauthorized` | Authentication required or invalid |
| `403 Forbidden` | Access denied |
| `404 Not Found` | Resource not found |
| `405 Method Not Allowed` | HTTP method not supported for the resource |
| `409 Conflict` | Request conflicts with current resource state |
| `422 Unprocessable Content` | Request content cannot be processed |
| `429 Too Many Requests` | Rate limit exceeded |
| `500 Internal Server Error` | Server-side failure |
| `502 Bad Gateway` | Invalid upstream response |
| `503 Service Unavailable` | Service temporarily unavailable |
| `504 Gateway Timeout` | Upstream server timed out |

Display only the HTTP status code:

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://example.com
```

Display useful transfer information:

```bash
curl -s -o /dev/null \
  -w "HTTP Status: %{http_code}\nTime: %{time_total}s\nContent Type: %{content_type}\n" \
  https://example.com
```

# 🗁 cURL and JSON APIs

cURL is widely used to test REST APIs and other HTTP-based services.

### 🖆 Request JSON Data

Request a JSON response:

```bash
curl \
  --header "Accept: application/json" \
  https://jsonplaceholder.typicode.com/posts/1
```

The `Accept` header communicates the response media types that the client prefers.

### 🖆 Send JSON Data

Use `Content-Type` to identify the request body format:

```bash
curl --request POST \
  --header "Content-Type: application/json" \
  --data '{"title":"Hello","body":"Testing cURL","userId":1}' \
  https://jsonplaceholder.typicode.com/posts
```

The server determines how to process the submitted data.

### 🖆 Format JSON Responses

If `jq` is installed, pipe JSON output into it:

```bash
curl -s https://jsonplaceholder.typicode.com/posts/1 | jq .
```

This produces formatted JSON output.

Other useful combinations:

```bash
curl -s https://jsonplaceholder.typicode.com/users | jq '.[].name'
```

```bash
curl -s https://jsonplaceholder.typicode.com/posts/1 | jq '.title'
```

# 🗁 cURL Configuration and Environment

cURL can read default settings from a configuration file.

On Linux and macOS, the commonly used configuration file is:

```text
~/.curlrc
```

Example:

```text
silent
show-error
location
```

These settings enable silent progress output, preserve error messages, and follow redirects.

You can override or disable configuration-file processing for an individual command:

```bash
curl --disable https://example.com
```

The `--disable` option must appear before other options and the URL.

### 🖆 Environment Variables

cURL can use environment variables for proxy configuration and other runtime settings.

Common proxy variables include:

```bash
HTTP_PROXY
HTTPS_PROXY
ALL_PROXY
NO_PROXY
```

Example:

```bash
export HTTPS_PROXY="http://proxy.example.com:8080"
```

Remove the setting:

```bash
unset HTTPS_PROXY
```

Proxy environment variable handling can differ across platforms and configurations. Check the cURL documentation for exact behavior.

# 🗁 Common cURL Errors

### 🖆 Could Not Resolve Host

Example:

```text
curl: (6) Could not resolve host
```

Possible causes:

* DNS resolution failure.
* Incorrect hostname.
* Network connectivity problems.
* Invalid DNS configuration.

Check DNS resolution:

```bash
getent hosts example.com
```

### 🖆 Connection Refused

Example:

```text
curl: (7) Failed to connect to example.com
```

Possible causes:

* The server is unavailable.
* The destination port is closed.
* A firewall blocks the connection.
* The service is listening on a different port.

Test a TCP connection:

```bash
nc -vz example.com 443
```

### 🖆 TLS Certificate Error

Example:

```text
curl: (60) SSL certificate problem
```

Possible causes:

* Expired certificate.
* Incorrect certificate hostname.
* Missing CA certificates.
* Untrusted certificate authority.
* Incorrect system date or time.

Check system time:

```bash
timedatectl
```

On Ubuntu and Debian, update the CA certificate package:

```bash
sudo apt update
sudo apt install --reinstall ca-certificates
sudo update-ca-certificates
```

### 🖆 HTTP 404 Response

Example:

```text
HTTP/1.1 404 Not Found
```

Possible causes:

* Incorrect endpoint.
* Resource does not exist.
* Incorrect API version.
* Resource is unavailable to the current application.

Inspect the URL and server response.

### 🖆 Empty Response

Possible causes:

* Server returned an empty response body.
* The request method is incorrect.
* The endpoint intentionally returns `204 No Content`.
* The server or an intermediary closed the connection unexpectedly.

Use verbose mode:

```bash
curl -v https://example.com
```

# 🗁 Practical Developer Workflows

### 🖆 Test an API Endpoint

```bash
curl -i https://jsonplaceholder.typicode.com/users
```

### 🖆 Check Website Availability

```bash
curl -I https://example.com
```

### 🖆 Measure Response Time

```bash
curl -s -o /dev/null \
  -w "Total time: %{time_total}s\n" \
  https://example.com
```

### 🖆 Inspect the Remote Server

```bash
curl -v https://example.com
```

### 🖆 Download a File

```bash
curl -L -O https://example.com/archive.zip
```

### 🖆 Test an API with a Custom Header

```bash
curl \
  --header "X-Application: Hands-on-Notes" \
  --header "Accept: application/json" \
  https://api.example.com/status
```

### 🖆 Use a Bearer Token

```bash
curl \
  --header "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  https://api.example.com/profile
```

Use a secure method to provide credentials in automated environments. Avoid committing access tokens to source control or exposing them in shared terminal logs.

# 🗁 Best Practices

* Prefer HTTPS for network communication.
* Use explicit HTTP methods when they clarify API intent.
* Set appropriate `Accept` and `Content-Type` headers.
* Use `--fail-with-body` when scripts need to treat HTTP error responses as failures while preserving response bodies.
* Use `--silent --show-error` for clean script output.
* Use `--connect-timeout` to limit connection establishment time.
* Use `--max-time` to limit total transfer time.
* Avoid disabling TLS certificate verification in production.
* Protect API keys, access tokens, and passwords.
* Avoid placing secrets directly in shell history.
* Use `--dump-header` or `--include` when inspecting response headers.
* Check the HTTP status code rather than assuming that a successful cURL process means the HTTP request succeeded.
* Consult the installed version's manual because supported options can vary.

Example of a script-friendly request:

```bash
curl --fail-with-body \
  --silent \
  --show-error \
  --connect-timeout 5 \
  --max-time 20 \
  --header "Accept: application/json" \
  https://api.example.com/health
```

# 🗁 Practice Exercises

### 🖆 Beginner Exercises

* Check the installed cURL version.
* Retrieve the HTML source of `https://example.com`.
* Display only the response headers.
* Follow redirects from an HTTP URL.
* Save a webpage to a local file.
* Display the HTTP status code.

### 🖆 Intermediate Exercises

* Send a custom User-Agent header.
* Request JSON from a public test API.
* Format the response using `jq`.
* Submit JSON data using POST.
* Inspect request and response headers using verbose mode.
* Measure total request time.
* Configure a connection timeout.

### 🖆 Advanced Exercises

* Create a shell script that checks multiple API endpoints.
* Implement a health-check command that exits unsuccessfully for HTTP error responses.
* Send a Bearer token to an authenticated API.
* Test an API through an HTTP proxy.
* Download a file and verify its checksum.
* Capture response headers and body into separate files.
* Compare response times between two API endpoints.

# 🗁 Knowledge Check

* What is the difference between cURL and libcurl?
* What does the `-L` option do?
* What is the difference between `-i` and `-I`?
* How can you send a custom HTTP header?
* How can you submit JSON data?
* What does HTTP status code `401` mean?
* How can you display only the HTTP status code?
* Why should TLS certificate verification not be disabled in production?
* What is the purpose of `--fail-with-body`?
* How can you inspect detailed connection and request information?

# 🗁 References

* [Official cURL Documentation](https://curl.se/docs/)
* [cURL Command-Line Manual](https://curl.se/docs/manpage.html)
* [cURL Installation Guide](https://curl.se/docs/install.html)
* [libcurl Documentation](https://curl.se/libcurl/)
* [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
* [HTTP Status Codes — MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
