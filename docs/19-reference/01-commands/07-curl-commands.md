# cURL Commands Reference

**cURL (Client URL)** is a command-line tool and library for transferring data between servers using URLs. It supports HTTP, HTTPS, FTP, FTPS, SFTP, SMTP, and several other protocols.

Developers and system administrators commonly use cURL for API testing, HTTP debugging, file transfers, authentication, server connectivity checks, and automation.

This reference covers practical cURL commands, options, examples, troubleshooting, and common workflows.

# 🗁 Introduction to cURL

Check the installed cURL version:

```bash
curl --version
```

Display basic help:

```bash
curl --help
```

Display detailed manual:

```bash
curl --manual
```

Display version and supported protocols:

```bash
curl -V
```

Check the installed executable:

```bash
which curl
```

On Windows PowerShell:

```powershell
Get-Command curl.exe
```

Check whether a website responds:

```bash
curl https://example.com
```

# 🗁 Installing cURL

**Ubuntu and Debian:**

```bash
sudo apt update
sudo apt install curl
```

**Fedora:**

```bash
sudo dnf install curl
```

**Arch Linux:**

```bash
sudo pacman -S curl
```

**macOS with Homebrew:**

```bash
brew install curl
```

**Windows with WinGet:**

```powershell
winget install cURL.cURL
```

Verify the installation:

```bash
curl --version
```

# 🗁 Basic HTTP Requests

Send a basic GET request:

```bash
curl https://example.com
```

Display the response body without progress output:

```bash
curl -s https://example.com
```

Display response headers and body:

```bash
curl -i https://example.com
```

Display only response headers using HEAD:

```bash
curl -I https://example.com
```

Follow HTTP redirects:

```bash
curl -L https://example.com
```

Follow redirects and display response headers:

```bash
curl -i -L https://example.com
```

Display detailed connection information:

```bash
curl -v https://example.com
```

Send a request without displaying the response body:

```bash
curl -o /dev/null https://example.com
```

On Windows PowerShell, use `NUL` instead of `/dev/null`:

```powershell
curl.exe -o NUL https://example.com
```

# 🗁 HTTP Methods

**GET request:**

```bash
curl -X GET https://api.example.com/users
```

GET is the default HTTP method when no request body or alternative method is specified.

**POST request:**

```bash
curl -X POST https://api.example.com/users
```

**PUT request:**

```bash
curl -X PUT https://api.example.com/users/1
```

**PATCH request:**

```bash
curl -X PATCH https://api.example.com/users/1
```

**DELETE request:**

```bash
curl -X DELETE https://api.example.com/users/1
```

**HEAD request:**

```bash
curl -I https://api.example.com/users
```

**OPTIONS request:**

```bash
curl -X OPTIONS https://api.example.com/users
```

Use `-X` to specify a method explicitly. For ordinary HEAD requests, prefer `-I`, which configures cURL to retrieve headers without downloading the response body.

# 🗁 Request Headers

Add a custom header:

```bash
curl -H "Content-Type: application/json" \
  https://api.example.com/users
```

Add multiple headers:

```bash
curl https://api.example.com/users \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "X-Client: MyApplication"
```

Set an authorization header:

```bash
curl https://api.example.com/profile \
  -H "Authorization: Bearer $API_TOKEN"
```

Set a custom user agent:

```bash
curl -A "MyApplication/1.0" https://example.com
```

Set an Accept header:

```bash
curl -H "Accept: application/json" https://api.example.com
```

Set a custom Referer:

```bash
curl -e "https://example.com" https://api.example.com
```

Set a custom Host header:

```bash
curl -H "Host: example.com" https://127.0.0.1
```

Send a header without a value:

```bash
curl -H "X-Custom-Header:" https://api.example.com
```

Remove a default header:

```bash
curl -H "Accept:" https://api.example.com
```

# 🗁 Query Parameters

Send query parameters directly:

```bash
curl "https://api.example.com/users?page=1&limit=10"
```

Use `-G` to append data to the URL query string:

```bash
curl -G https://api.example.com/users \
  --data-urlencode "search=John Doe" \
  --data-urlencode "page=1"
```

Send multiple encoded parameters:

```bash
curl -G https://api.example.com/products \
  --data-urlencode "category=books" \
  --data-urlencode "sort=price" \
  --data-urlencode "keyword=software engineering"
```

`--data-urlencode` encodes parameter values. The `-G` option places the supplied data in the URL and sends a GET request.

# 🗁 Sending JSON Data

Send JSON using POST:

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John","email":"john@example.com"}'
```

Use `--data`:

```bash
curl --data '{"name":"John"}' \
  -H "Content-Type: application/json" \
  https://api.example.com/users
```

Use `--data-raw`:

```bash
curl --data-raw '{"name":"John"}' \
  -H "Content-Type: application/json" \
  https://api.example.com/users
```

Read JSON from a file:

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  --data @payload.json
```

Send JSON stored in a shell variable:

```bash
JSON='{"name":"John","email":"john@example.com"}'

curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  --data "$JSON"
```

Send a JSON body without form-style processing:

```bash
curl --data-binary @payload.json \
  -H "Content-Type: application/json" \
  https://api.example.com/users
```

The `--data` option treats data as form-style data and removes carriage returns, newlines, and null bytes when reading from a file. Use `--data-binary` when the request body must be transmitted without those transformations.

# 🗁 Form Data Submission

Send URL-encoded form data:

```bash
curl -X POST https://api.example.com/login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data "username=john&password=example"
```

Send individual form fields:

```bash
curl https://api.example.com/register \
  --data-urlencode "username=John Doe" \
  --data-urlencode "email=john@example.com"
```

Send multipart form data:

```bash
curl -X POST https://api.example.com/register \
  -F "name=John" \
  -F "email=john@example.com"
```

Upload a file using multipart form data:

```bash
curl -X POST https://api.example.com/upload \
  -F "file=@document.pdf"
```

Specify a filename:

```bash
curl -F "file=@document.pdf;filename=report.pdf" \
  https://api.example.com/upload
```

Specify a MIME type:

```bash
curl -F "file=@image.png;type=image/png" \
  https://api.example.com/upload
```

Send multiple files:

```bash
curl https://api.example.com/upload \
  -F "documents=@document1.pdf" \
  -F "documents=@document2.pdf"
```

# 🗁 Authentication

**Basic authentication:**

```bash
curl -u username:password https://api.example.com
```

Prompt for the password:

```bash
curl -u username https://api.example.com
```

**Bearer token authentication:**

```bash
curl https://api.example.com/profile \
  -H "Authorization: Bearer $API_TOKEN"
```

**API key in a header:**

```bash
curl https://api.example.com/data \
  -H "X-API-Key: $API_KEY"
```

**API key in a query parameter:**

```bash
curl "https://api.example.com/data?api_key=$API_KEY"
```

**Digest authentication:**

```bash
curl --digest -u username:password \
  https://api.example.com
```

**AWS Signature Version 4 authentication:**

```bash
curl --aws-sigv4 "aws:amz:region:service" \
  --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
  https://api.example.com
```

Avoid hardcoding credentials in scripts or commands that may be saved in shell history. Prefer environment variables, secure credential stores, and CI/CD secret management.

# 🗁 Downloading Files

Download a file using its remote filename:

```bash
curl -O https://example.com/file.zip
```

Save a file with a custom name:

```bash
curl -o download.zip https://example.com/file.zip
```

Follow redirects while downloading:

```bash
curl -L -O https://example.com/file.zip
```

Resume an interrupted download:

```bash
curl -C - -O https://example.com/file.zip
```

Display a progress bar:

```bash
curl --progress-bar -O https://example.com/file.zip
```

Download multiple files:

```bash
curl -O https://example.com/file1.zip \
     -O https://example.com/file2.zip
```

Download with a connection timeout:

```bash
curl --connect-timeout 10 \
  -O https://example.com/file.zip
```

Set a maximum transfer duration:

```bash
curl --max-time 120 \
  -O https://example.com/file.zip
```

Use the filename provided by the server's Content-Disposition header:

```bash
curl -L -J -O https://example.com/download
```

`-J` should be used together with `-O`. Validate server-provided filenames before relying on them in automated workflows.

# 🗁 Uploading Files

Upload a file using HTTP PUT:

```bash
curl -T file.txt \
  https://example.com/upload/file.txt
```

Equivalent option:

```bash
curl --upload-file file.txt \
  https://example.com/upload/file.txt
```

Upload using HTTP POST and multipart form data:

```bash
curl -X POST https://api.example.com/upload \
  -F "file=@document.pdf"
```

Upload with authorization:

```bash
curl -T backup.tar.gz \
  -H "Authorization: Bearer $API_TOKEN" \
  https://api.example.com/upload/backup.tar.gz
```

Upload using FTP:

```bash
curl -T file.txt ftp://ftp.example.com/uploads/
```

The server must support the selected upload method and destination.

# 🗁 Response Headers and Status Codes

Display response headers and body:

```bash
curl -i https://api.example.com/users
```

Display only response headers:

```bash
curl -I https://api.example.com/users
```

Display response headers while discarding the body:

```bash
curl -s -D - -o /dev/null \
  https://api.example.com
```

Save response headers to a file:

```bash
curl -D headers.txt https://api.example.com
```

Save the response body:

```bash
curl -o response.json https://api.example.com/users
```

Display only the HTTP status code:

```bash
curl -s -o /dev/null \
  -w "%{http_code}\n" \
  https://api.example.com
```

Display status code and response time:

```bash
curl -s -o /dev/null \
  -w "HTTP Status: %{http_code}\nTime: %{time_total}s\n" \
  https://api.example.com
```

Display multiple response details:

```bash
curl -s -o /dev/null \
  -w "HTTP: %{http_code}\nURL: %{url_effective}\nContent Type: %{content_type}\nDownload Size: %{size_download}\nTotal Time: %{time_total}s\n" \
  https://api.example.com
```

# 🗁 HTTP Error Handling

Return a nonzero exit status for HTTP responses with status codes of 400 or higher:

```bash
curl --fail https://api.example.com/users
```

Preserve the response body while returning an error for HTTP failure responses:

```bash
curl --fail-with-body https://api.example.com/users
```

Display errors without progress output:

```bash
curl --silent --show-error https://api.example.com
```

Combine error handling and silent output:

```bash
curl --fail --silent --show-error \
  https://api.example.com/users
```

Check the HTTP status code in a shell script:

```bash
STATUS=$(curl -s -o /dev/null \
  -w "%{http_code}" \
  https://api.example.com)

if [ "$STATUS" = "200" ]; then
  echo "Request successful"
else
  echo "Request failed: HTTP $STATUS"
fi
```

`--fail` handles HTTP error responses but does not classify every possible application-level failure as an error. For example, an API may return HTTP 200 with an error message in its JSON response.

# 🗁 Redirect Handling

Follow redirects:

```bash
curl -L https://example.com
```

Limit the number of redirects:

```bash
curl -L --max-redirs 5 https://example.com
```

Display redirect response headers:

```bash
curl -I https://example.com
```

Follow redirects and save the response:

```bash
curl -L -o page.html https://example.com
```

Display the final effective URL:

```bash
curl -s -L -o /dev/null \
  -w "%{url_effective}\n" \
  https://example.com
```

Control forwarding of credentials during redirects:

```bash
curl -L https://example.com
```

By default, cURL restricts forwarding sensitive credentials such as authorization headers to different origins. Avoid options such as `--location-trusted` unless forwarding credentials to another host is explicitly required and trusted.

# 🗁 Cookie Management

Send a cookie:

```bash
curl -b "session_id=abc123" https://example.com
```

Send multiple cookies:

```bash
curl -b "session_id=abc123; theme=dark" \
  https://example.com
```

Read cookies from a file:

```bash
curl -b cookies.txt https://example.com
```

Save cookies to a file:

```bash
curl -c cookies.txt https://example.com
```

Read and save cookies:

```bash
curl -b cookies.txt -c cookies.txt \
  https://example.com
```

Use a cookie file across multiple requests:

```bash
curl -c cookies.txt https://example.com/login

curl -b cookies.txt https://example.com/dashboard
```

# 🗁 HTTP Compression

Request supported compressed responses:

```bash
curl --compressed https://example.com
```

Specify accepted compression formats:

```bash
curl -H "Accept-Encoding: gzip, deflate" \
  https://example.com
```

Inspect response headers:

```bash
curl -I https://example.com
```

The `--compressed` option requests supported compression and automatically decompresses the response. Explicitly setting `Accept-Encoding` does not provide the same automatic decompression behavior unless the corresponding option is also configured.

# 🗁 Proxy Configuration

Use an HTTP proxy:

```bash
curl -x http://proxy.example.com:8080 \
  https://example.com
```

Use a proxy with authentication:

```bash
curl -x http://proxy.example.com:8080 \
  -U username:password \
  https://example.com
```

Use a SOCKS5 proxy:

```bash
curl --proxy socks5://127.0.0.1:9050 \
  https://example.com
```

Use SOCKS5 with hostname resolution through the proxy:

```bash
curl --proxy socks5h://127.0.0.1:9050 \
  https://example.com
```

Bypass proxy configuration:

```bash
curl --noproxy "*" https://example.com
```

Configure proxy environment variables:

```bash
export HTTP_PROXY=http://proxy.example.com:8080
export HTTPS_PROXY=http://proxy.example.com:8080
```

Remove proxy environment variables:

```bash
unset HTTP_PROXY
unset HTTPS_PROXY
```

For scripts and production environments, use appropriate credential handling when proxy authentication is required.

# 🗁 TLS and SSL Options

Make an HTTPS request with certificate verification:

```bash
curl https://example.com
```

Display TLS connection information:

```bash
curl -v https://example.com
```

Specify a custom CA certificate:

```bash
curl --cacert ca-cert.pem https://example.com
```

Specify a client certificate:

```bash
curl --cert client-cert.pem https://example.com
```

Specify a private key:

```bash
curl --key client-key.pem https://example.com
```

Use TLS 1.2:

```bash
curl --tlsv1.2 https://example.com
```

Use TLS 1.3:

```bash
curl --tlsv1.3 https://example.com
```

Disable certificate verification:

```bash
curl -k https://example.com
```

Equivalent option:

```bash
curl --insecure https://example.com
```

Disabling certificate verification is suitable only for controlled testing. It removes an important protection against server impersonation and should not be used for ordinary production requests.

# 🗁 Connection and Timeout Options

Set a connection timeout:

```bash
curl --connect-timeout 10 https://example.com
```

Set a maximum request duration:

```bash
curl --max-time 30 https://example.com
```

Set a low-speed limit and timeout:

```bash
curl --speed-time 30 \
  --speed-limit 1024 \
  https://example.com
```

Limit the maximum downloaded file size:

```bash
curl --max-filesize 10485760 \
  https://example.com/file.zip
```

Retry a failed transfer:

```bash
curl --retry 3 https://example.com
```

Set a retry delay:

```bash
curl --retry 3 --retry-delay 2 \
  https://example.com
```

Use an increasing retry delay:

```bash
curl --retry 5 --retry-all-errors \
  https://example.com
```

Retries should be used carefully with requests that create or modify server-side resources. Repeating a non-idempotent POST request can create duplicate records or trigger an operation more than once.

# 🗁 Verbose and Debugging Options

Display detailed request and response information:

```bash
curl -v https://example.com
```

Enable verbose output:

```bash
curl --verbose https://example.com
```

Show errors while suppressing progress output:

```bash
curl -sS https://example.com
```

Save a detailed trace:

```bash
curl --trace trace.log https://example.com
```

Save a readable trace:

```bash
curl --trace-ascii trace.txt https://example.com
```

Display total transfer time:

```bash
curl -s -o /dev/null \
  -w "Total Time: %{time_total}s\n" \
  https://example.com
```

Display DNS lookup time:

```bash
curl -s -o /dev/null \
  -w "DNS: %{time_namelookup}s\n" \
  https://example.com
```

Display connection time:

```bash
curl -s -o /dev/null \
  -w "Connect: %{time_connect}s\n" \
  https://example.com
```

Display TLS handshake time:

```bash
curl -s -o /dev/null \
  -w "TLS: %{time_appconnect}s\n" \
  https://example.com
```

Display the time to first byte:

```bash
curl -s -o /dev/null \
  -w "TTFB: %{time_starttransfer}s\n" \
  https://example.com
```

Display total request timing:

```bash
curl -s -o /dev/null \
  -w "DNS: %{time_namelookup}s\nConnect: %{time_connect}s\nTLS: %{time_appconnect}s\nTTFB: %{time_starttransfer}s\nTotal: %{time_total}s\n" \
  https://example.com
```

Verbose output and traces can contain credentials, cookies, tokens, and private request data. Review them before sharing or storing them.

# 🗁 DNS and Network Diagnostics

Force IPv4:

```bash
curl -4 https://example.com
```

Force IPv6:

```bash
curl -6 https://example.com
```

Resolve a hostname to a specific IP address:

```bash
curl --resolve example.com:443:203.0.113.10 \
  https://example.com
```

Connect to a different hostname and port while retaining the original URL hostname:

```bash
curl --connect-to example.com:443:backend.example.net:443 \
  https://example.com
```

Connect directly to an IP address:

```bash
curl https://203.0.113.10
```

A direct HTTPS request to an IP address may fail certificate validation because the certificate is usually issued for a DNS hostname. Use `--resolve` when testing a particular server IP while preserving the original hostname and TLS verification.

Test a local development server:

```bash
curl http://localhost:3000
```

Test a specific local port:

```bash
curl http://127.0.0.1:8080
```

# 🗁 FTP and SFTP Transfers

List an FTP directory:

```bash
curl ftp://ftp.example.com/
```

Download an FTP file:

```bash
curl -O ftp://ftp.example.com/file.txt
```

Authenticate to FTP:

```bash
curl -u username:password ftp://ftp.example.com/
```

Upload using FTP:

```bash
curl -T file.txt ftp://ftp.example.com/uploads/
```

Download using SFTP:

```bash
curl -u username sftp://sftp.example.com/file.txt
```

Upload using SFTP:

```bash
curl -u username -T file.txt \
  sftp://sftp.example.com/uploads/
```

Use a private key for SFTP:

```bash
curl --key ~/.ssh/id_ed25519 \
  sftp://username@sftp.example.com/file.txt
```

SFTP support depends on the installed cURL build and its SSH library support. Prefer encrypted protocols such as SFTP over unencrypted FTP when transferring sensitive data.

# 🗁 SMTP and Email Transfers

Connect to an SMTP server:

```bash
curl smtp://mail.example.com:587
```

Authenticate with SMTP:

```bash
curl --url smtp://mail.example.com:587 \
  --user username:password
```

Send an email:

```bash
curl --url smtp://mail.example.com:587 \
  --mail-from sender@example.com \
  --mail-rcpt recipient@example.com \
  --upload-file email.txt
```

Example `email.txt`:

```text
From: sender@example.com
To: recipient@example.com
Subject: Test Email

This is a test email sent using cURL.
```

Use STARTTLS when required:

```bash
curl --url smtp://mail.example.com:587 \
  --ssl-reqd \
  --user username:password \
  --mail-from sender@example.com \
  --mail-rcpt recipient@example.com \
  --upload-file email.txt
```

# 🗁 HTTP API Testing

GET a collection of resources:

```bash
curl https://jsonplaceholder.typicode.com/posts
```

GET a specific resource:

```bash
curl https://jsonplaceholder.typicode.com/posts/1
```

POST JSON data:

```bash
curl -X POST https://jsonplaceholder.typicode.com/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"Hello","body":"Test content","userId":1}'
```

PUT a resource:

```bash
curl -X PUT https://jsonplaceholder.typicode.com/posts/1 \
  -H "Content-Type: application/json" \
  -d '{"id":1,"title":"Updated","body":"Updated content","userId":1}'
```

PATCH a resource:

```bash
curl -X PATCH https://jsonplaceholder.typicode.com/posts/1 \
  -H "Content-Type: application/json" \
  -d '{"title":"Updated title"}'
```

DELETE a resource:

```bash
curl -X DELETE https://jsonplaceholder.typicode.com/posts/1
```

Send an authenticated request:

```bash
curl https://api.example.com/profile \
  -H "Authorization: Bearer $API_TOKEN"
```

Format JSON output using jq:

```bash
curl -s https://api.example.com/users | jq .
```

Extract a specific JSON property:

```bash
curl -s https://api.example.com/users/1 | jq '.name'
```

# 🗁 Working with JSON Files

Send JSON from a file:

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  --data @users.json
```

Read JSON from standard input:

```bash
cat users.json | curl \
  -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  --data-binary @-
```

Save an API response:

```bash
curl -s https://api.example.com/users \
  -o users.json
```

Format the saved JSON:

```bash
jq . users.json
```

Extract a property:

```bash
jq '.name' users.json
```

# 🗁 HTTP Version Selection

Use HTTP/1.1:

```bash
curl --http1.1 https://example.com
```

Use HTTP/2:

```bash
curl --http2 https://example.com
```

Use HTTP/3 where supported:

```bash
curl --http3 https://example.com
```

Inspect the negotiated protocol:

```bash
curl -v https://example.com
```

HTTP/2 and HTTP/3 support depends on the installed cURL build and server capabilities.

# 🗁 Range Requests

Download a specific byte range:

```bash
curl -r 0-999 https://example.com/file.zip
```

Download from a specific byte offset:

```bash
curl -r 1000- https://example.com/file.zip
```

Save a byte range:

```bash
curl -r 0-1023 \
  -o part.bin \
  https://example.com/file.bin
```

Range requests depend on server support. Check the response status and `Content-Range` header when validating partial downloads.

# 🗁 Conditional HTTP Requests

Send an If-Modified-Since header:

```bash
curl -H "If-Modified-Since: Wed, 01 Jan 2025 00:00:00 GMT" \
  https://example.com
```

Send an If-None-Match header:

```bash
curl -H 'If-None-Match: "etag-value"' \
  https://example.com
```

Send an If-Match header:

```bash
curl -H 'If-Match: "etag-value"' \
  https://example.com
```

These headers support conditional requests, cache validation, and concurrency control.

# 🗁 Parallel Transfers

Download multiple files in parallel:

```bash
curl --parallel \
  -O https://example.com/file1.zip \
  -O https://example.com/file2.zip
```

Set the maximum number of parallel transfers:

```bash
curl --parallel --parallel-max 5 \
  -O https://example.com/file1.zip \
  -O https://example.com/file2.zip
```

Send multiple independent URL requests:

```bash
curl --parallel \
  https://example.com/file1 \
  https://example.com/file2
```

Parallel transfer support and behavior depend on the cURL version.

# 🗁 Configuration Files

Create a user-level cURL configuration file:

```bash
nano ~/.curlrc
```

Example configuration:

```text
silent
show-error
location
connect-timeout = 10
max-time = 30
user-agent = "MyApplication/1.0"
```

Use a configuration file explicitly:

```bash
curl --config ~/.curlrc https://example.com
```

Use a custom configuration file:

```bash
curl -K curl.conf https://example.com
```

Disable the default configuration file:

```bash
curl --disable https://example.com
```

Configuration files can contain sensitive settings. Protect their permissions and avoid committing credentials to version control.

# 🗁 Shell Scripting with cURL

Basic API request:

```bash
#!/usr/bin/env bash

API_URL="https://api.example.com/users"

curl --fail --silent --show-error "$API_URL"
```

GET request with error handling:

```bash
#!/usr/bin/env bash

API_URL="https://api.example.com/users"

if curl --fail --silent --show-error "$API_URL"; then
  echo "API request completed"
else
  echo "API request failed"
  exit 1
fi
```

POST JSON data:

```bash
#!/usr/bin/env bash

API_URL="https://api.example.com/users"

curl --fail --silent --show-error \
  -X POST "$API_URL" \
  -H "Content-Type: application/json" \
  -d '{"name":"John","email":"john@example.com"}'
```

Use a bearer token from an environment variable:

```bash
#!/usr/bin/env bash

API_URL="https://api.example.com/profile"

if [ -z "${API_TOKEN:-}" ]; then
  echo "API_TOKEN is not configured"
  exit 1
fi

curl --fail --silent --show-error \
  -H "Authorization: Bearer $API_TOKEN" \
  "$API_URL"
```

Download with retries:

```bash
#!/usr/bin/env bash

URL="https://example.com/file.zip"

curl --fail --location \
  --retry 3 \
  --connect-timeout 10 \
  --max-time 120 \
  --output file.zip \
  "$URL"
```

Check HTTP status in a script:

```bash
#!/usr/bin/env bash

URL="https://api.example.com/health"

STATUS=$(curl -s -o /dev/null -w "%{http_code}" "$URL")

if [ "$STATUS" -ge 200 ] && [ "$STATUS" -lt 300 ]; then
  echo "Service is healthy"
else
  echo "Service returned HTTP $STATUS"
  exit 1
fi
```

# 🗁 Common cURL Options

| Option | Description |
|---|---|
| `-X` | Specify the HTTP method |
| `-H` | Add a request header |
| `-d` | Send request data |
| `--data` | Send form-style request data |
| `--data-raw` | Send request data without interpreting a leading `@` as a filename |
| `--data-binary` | Send request data without text-oriented transformations |
| `--data-urlencode` | URL-encode request data |
| `-F` | Send multipart form data |
| `-u` | Specify authentication credentials |
| `-A` | Set the user agent |
| `-e` | Set the Referer |
| `-b` | Send cookies |
| `-c` | Save cookies |
| `-o` | Save output to a filename |
| `-O` | Save using the remote filename |
| `-J` | Use the server-provided filename with `-O` |
| `-T` | Upload a file |
| `-L` | Follow redirects |
| `-I` | Retrieve response headers only |
| `-i` | Include response headers in output |
| `-s` | Silent mode |
| `-S` | Show errors in silent mode |
| `-v` | Verbose output |
| `-k` | Disable TLS certificate verification |
| `-G` | Append supplied data to the URL query string |
| `-r` | Request a byte range |
| `-w` | Write transfer information |
| `-D` | Save response headers |
| `-x` | Use a proxy |
| `-4` | Force IPv4 |
| `-6` | Force IPv6 |
| `-K` | Read configuration from a file |
| `-m` | Set maximum transfer time |
| `-C` | Resume a transfer |
| `--fail` | Return an error for HTTP responses with status codes of 400 or higher |
| `--fail-with-body` | Return an error while preserving the response body |
| `--retry` | Retry failed transfers under supported conditions |
| `--compressed` | Request and automatically decompress supported compressed responses |
| `--connect-timeout` | Set the connection timeout |
| `--max-time` | Set the maximum operation duration |
| `--resolve` | Provide a custom hostname-to-IP mapping |
| `--connect-to` | Connect to a different destination hostname or port |
| `--noproxy` | Bypass configured proxies |
| `--parallel` | Perform parallel transfers |
| `--cacert` | Specify a CA certificate |
| `--cert` | Specify a client certificate |
| `--key` | Specify a private key |
| `--config` | Read options from a configuration file |
| `--disable` | Disable the default configuration file |

# 🗁 Common cURL Write-Out Variables

| Variable | Description |
|---|---|
| `%{http_code}` | HTTP response status code |
| `%{url_effective}` | Final effective URL |
| `%{content_type}` | Response content type |
| `%{size_download}` | Number of downloaded bytes |
| `%{size_upload}` | Number of uploaded bytes |
| `%{time_namelookup}` | DNS lookup time |
| `%{time_connect}` | Time until connection establishment |
| `%{time_appconnect}` | Time until TLS handshake completion |
| `%{time_starttransfer}` | Time until the first response byte |
| `%{time_total}` | Total transfer time |
| `%{remote_ip}` | Remote server IP address |
| `%{remote_port}` | Remote server port |
| `%{local_ip}` | Local client IP address |
| `%{local_port}` | Local client port |
| `%{num_redirects}` | Number of redirects followed |

Use `curl --help all` or the official manual to check available variables for the installed version.

# 🗁 Common cURL Exit Codes

| Exit Code | Meaning |
|---|---|
| `0` | Successful operation |
| `1` | Unsupported protocol |
| `2` | Failed to initialize |
| `3` | Malformed URL |
| `5` | Could not resolve proxy |
| `6` | Could not resolve host |
| `7` | Failed to connect to host |
| `18` | Partial file transfer |
| `22` | HTTP error when using `--fail` |
| `23` | Write error |
| `26` | Read error |
| `28` | Operation timed out |
| `35` | TLS connection error |
| `47` | Too many redirects |
| `52` | Empty server response |
| `55` | Failed sending network data |
| `56` | Failed receiving network data |
| `60` | Certificate verification problem |
| `77` | Problem with the CA certificate file |

Check the exit status:

```bash
curl https://example.com

echo $?
```

Use an exit status in a script:

```bash
if curl --fail --silent --show-error https://example.com; then
  echo "Request successful"
else
  echo "Request failed"
fi
```

# 🗁 Common cURL Workflows

**Check website availability:**

```bash
curl -I https://example.com
```

**Inspect HTTP response details:**

```bash
curl -i https://api.example.com/users
```

**Retrieve a JSON API response:**

```bash
curl -s https://api.example.com/users | jq .
```

**Send authenticated JSON:**

```bash
curl -X POST https://api.example.com/users \
  -H "Authorization: Bearer $API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"John"}'
```

**Download a file:**

```bash
curl -L -O https://example.com/file.zip
```

**Resume a download:**

```bash
curl -C - -O https://example.com/file.zip
```

**Upload a document:**

```bash
curl -X POST https://api.example.com/upload \
  -F "file=@document.pdf"
```

**Measure API response time:**

```bash
curl -s -o /dev/null \
  -w "HTTP: %{http_code}\nTime: %{time_total}s\n" \
  https://api.example.com
```

**Test a local development server:**

```bash
curl -v http://localhost:3000
```

**Test a particular server IP while preserving hostname verification:**

```bash
curl --resolve example.com:443:203.0.113.10 \
  https://example.com
```

# 🗁 Best Practices

* Prefer HTTPS for requests containing sensitive information.
* Use environment variables or secure credential stores for API tokens.
* Avoid putting passwords and secrets directly in command-line arguments.
* Use `--fail` or `--fail-with-body` in scripts that must detect HTTP errors.
* Set connection and overall timeouts for automated requests.
* Use retries for transient failures, taking care with non-idempotent operations.
* Use `--data-urlencode` for query parameters that need URL encoding.
* Use `--data-binary` when the request body must be transmitted without text-oriented transformations.
* Verify TLS certificates during normal operation.
* Use `--cacert` to configure trusted certificate authorities when necessary.
* Avoid `--insecure` in production.
* Inspect redirects before forwarding credentials to another host.
* Review verbose output and trace files before sharing them.
* Validate downloaded files before using them.
* Check exit codes in shell automation.
* Use frozen and predictable request parameters in repeatable scripts.
* Verify that the installed cURL build supports the required protocols and features.

# 🗁 Official Documentation

* [cURL Official Website](https://curl.se/)
* [cURL Command-Line Manual](https://curl.se/docs/manpage.html)
* [cURL Documentation](https://curl.se/docs/)
* [cURL Tutorial](https://curl.se/docs/tutorial.html)
* [HTTP Scripting with cURL](https://curl.se/docs/httpscripting.html)
* [cURL FAQ](https://curl.se/docs/faq.html)
* [cURL Exit Codes](https://curl.se/libcurl/c/libcurl-errors.html)
* [cURL GitHub Repository](https://github.com/curl/curl)
