# cURL

Command-Line URL Transfer & HTTP Client

cURL is a powerful command-line tool for transferring data using URLs. It supports multiple network protocols and is widely used for API testing, HTTP communication, file transfers, automation, debugging, and DevOps workflows.

For software engineers and developers, cURL is especially useful for:

* Testing REST APIs.
* Sending HTTP requests.
* Debugging server responses.
* Uploading and downloading files.
* Managing authentication.
* Inspecting HTTP headers.
* Testing HTTPS and TLS connections.
* Automating network operations.
* Integrating API calls into shell scripts and CI/CD pipelines.

# 🗁 WHAT IS cURL?

cURL stands for **Client URL**.

It is a command-line tool and library used to transfer data between systems through network protocols.

The command-line utility is:

```bash
curl
```

The underlying library is:

```text
libcurl
```

### 🖆 cURL vs libcurl

| Component | Description |
| --- | --- |
| cURL | Command-line data transfer utility |
| libcurl | Library used by applications to perform data transfers |

Developers use the cURL command directly in terminals, while software applications can integrate libcurl through supported programming language bindings.

### 🖆 Supported Protocols

Depending on the installed build, cURL supports protocols such as:

* HTTP
* HTTPS
* FTP
* FTPS
* SFTP
* SCP
* SMTP
* SMTPS
* IMAP
* IMAPS
* POP3
* POP3S
* LDAP
* LDAPS
* MQTT
* SMB
* SMBS
* TELNET
* TFTP
* FILE

Available protocols depend on how cURL was compiled and packaged.

### 🖆 How cURL Works

A typical HTTP request follows this process:

```mermaid
flowchart TD
    A["Developer runs curl command"] --> B["cURL parses URL and options"]
    B --> C["DNS resolution"]
    C --> D["Establish network connection"]
    D --> E["TLS handshake if HTTPS"]
    E --> F["Send HTTP request"]
    F --> G["Server processes request"]
    G --> H["Server sends HTTP response"]
    H --> I["cURL displays or saves response"]
```

# 🗁 WHY USE cURL?

### 🖆 API Development

Test backend endpoints without requiring a graphical API client.

Example:

```bash
curl https://api.example.com/users
```

### 🖆 Backend Debugging

Inspect HTTP response headers and status codes.

```bash
curl -i https://example.com
```

### 🖆 File Transfer

Download files directly from a server.

```bash
curl -O https://example.com/file.zip
```

### 🖆 Authentication Testing

Send authenticated requests using API tokens.

```bash
curl \
  -H "Authorization: Bearer YOUR_TOKEN" \
  https://api.example.com/profile
```

### 🖆 Automation

Integrate HTTP requests into shell scripts.

```bash
#!/usr/bin/env bash

response=$(curl -fsS https://api.example.com/health)

printf '%s\n' "$response"
```

# 🗁 cURL REQUEST ARCHITECTURE

cURL handles several parts of a network transfer:

| Layer | Responsibility |
| --- | --- |
| Command-line options | Configure the request |
| URL parser | Interpret the destination |
| DNS resolver | Resolve the hostname |
| TCP / QUIC | Establish transport connectivity |
| TLS | Secure HTTPS communication |
| HTTP | Exchange requests and responses |
| Output handling | Display or save received data |

The exact transport stack depends on the protocol, cURL build, and operating system.

### 🖆 HTTP Request Lifecycle

```mermaid
sequenceDiagram
    participant C as cURL Client
    participant D as DNS Resolver
    participant S as Server
    C->>D: Resolve hostname
    D-->>C: Return IP address
    C->>S: Establish connection
    Note over C,S: TLS handshake for HTTPS
    C->>S: Send HTTP request
    S->>S: Process request
    S-->>C: Return HTTP response
    C->>C: Display or save response
```

# 🗁 cURL AND HTTP

cURL is frequently used to communicate with HTTP servers and REST APIs.

An HTTP request generally contains:

* Request method.
* Request URL.
* Request headers.
* Optional request body.

An HTTP response generally contains:

* Status code.
* Response headers.
* Optional response body.

Example:

```bash
curl -i https://api.example.com/users
```

Possible response:

```http
HTTP/2 200
content-type: application/json
cache-control: no-cache

[
  {
    "id": 1,
    "name": "John"
  }
]
```

### 🖆 Common HTTP Methods

| Method | Purpose |
| --- | --- |
| GET | Retrieve resources |
| POST | Create or submit resources |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |
| HEAD | Retrieve response headers |
| OPTIONS | Inspect supported communication options |

### 🖆 HTTP Status Codes

| Status | Meaning |
| --- | --- |
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301 | Moved Permanently |
| 302 | Found |
| 304 | Not Modified |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

# 🗁 cURL FOR DEVELOPERS

### 🖆 Frontend Development

Use cURL to:

* Test backend API endpoints.
* Verify CORS-related response headers.
* Inspect authentication behavior.
* Debug request payloads.
* Test JSON responses.
* Verify HTTP caching behavior.

### 🖆 Backend Development

Use cURL to:

* Test controller endpoints.
* Validate request methods.
* Inspect response codes.
* Test middleware.
* Verify authentication and authorization.
* Reproduce production API issues.

### 🖆 DevOps

Use cURL to:

* Check service health.
* Download deployment artifacts.
* Verify reverse-proxy configuration.
* Test TLS certificates.
* Monitor HTTP endpoints.
* Integrate API calls into deployment scripts.

Example health check:

```bash
curl -fsS https://example.com/health
```

### 🖆 CI/CD

Use cURL in automation pipelines to:

* Trigger deployment webhooks.
* Call external APIs.
* Download build dependencies.
* Verify application availability.
* Send deployment notifications.

# 🗁 cURL COMMAND STRUCTURE

Basic syntax:

```bash
curl [options] [URL]
```

Example:

```bash
curl https://example.com
```

Multiple options can be combined:

```bash
curl -i -L -sS https://example.com
```

### 🖆 Command Components

| Component | Description |
| --- | --- |
| `curl` | Execute the cURL utility |
| `-i` | Include response headers |
| `-L` | Follow HTTP redirects |
| `-s` | Silent mode |
| `-S` | Display errors in silent mode |
| URL | Destination resource |

### 🖆 Display Help

```bash
curl --help
```

Display the full manual:

```bash
man curl
```

Display version and supported features:

```bash
curl --version
```

Example:

```text
curl 8.x.x
Protocols: dict file ftp ftps http https imap imaps mqtt pop3 pop3s
Features: SSL IPv6 HTTP2 HTTPS-proxy UnixSockets
```

The displayed version, protocols, and features depend on your installation.

# 🗁 cURL ON DIFFERENT OPERATING SYSTEMS

### 🖆 Ubuntu / Debian

Install:

```bash
sudo apt update
sudo apt install curl
```

Verify:

```bash
curl --version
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

Install through Homebrew if required:

```bash
brew install curl
```

### 🖆 Windows

Modern Windows versions generally include cURL.

Check:

```powershell
curl.exe --version
```

In Windows PowerShell, `curl` may be an alias for `Invoke-WebRequest` in some environments. Use `curl.exe` when you specifically need the native cURL executable.

# 🗁 BASIC cURL WORKFLOW

A typical API testing workflow:

```mermaid
flowchart TD
    A["Identify API endpoint"] --> B["Choose HTTP method"]
    B --> C["Configure headers"]
    C --> D{"Request needs a body?"}
    D -->|Yes| E["Prepare request payload"]
    D -->|No| F["Send request"]
    E --> F
    F --> G["Inspect HTTP status"]
    G --> H["Inspect response headers"]
    H --> I["Inspect response body"]
    I --> J["Debug or automate"]
```

Example:

```bash
curl -i https://jsonplaceholder.typicode.com/users
```

This sends an HTTP GET request and includes response headers in the output.

# 🗁 PRACTICAL EXERCISES

1. Check your installed cURL version.
2. Send a GET request to a public API.
3. Display HTTP response headers.
4. Follow an HTTP redirect.
5. Download a sample file.
6. Test an API endpoint from your local backend.
7. Inspect an HTTP status code.
8. Compare cURL behavior with Postman.
9. Write a shell script that checks an application's health endpoint.
10. Use cURL in a CI/CD pipeline to verify a deployed application.

# 🗁 QUICK REFERENCE

| Task | Command |
| --- | --- |
| Display version | `curl --version` |
| Display help | `curl --help` |
| Display manual | `man curl` |
| GET request | `curl URL` |
| Include headers | `curl -i URL` |
| Follow redirects | `curl -L URL` |
| Silent request with errors | `curl -sS URL` |
| Save response to file | `curl -o file URL` |
| Save using remote filename | `curl -O URL` |
| Show detailed diagnostics | `curl -v URL` |

# 🗁 RESOURCES & REFERENCES

* [Official cURL Website](https://curl.se/)
* [cURL Documentation](https://curl.se/docs/)
* [cURL Man Page](https://curl.se/docs/manpage.html)
* [Everything cURL](https://everything.curl.dev/)
* [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
* [MDN HTTP Documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP)

**Related Hands-on-Notes documents:**

* `01-vscode/`
* `03-postman/`
* `05-curl/`
