# cURL Practical Examples

cURL is a versatile command-line tool for transferring data using URLs. It is widely used for API development, backend engineering, server administration, automation, debugging, and network troubleshooting.

This document brings together practical cURL commands and workflows for everyday development and IT operations.

Topics include:

* HTTP methods and API requests.
* Request headers and authentication.
* JSON and form submissions.
* File uploads and downloads.
* Cookies and sessions.
* Proxy and TLS configuration.
* API testing and debugging.
* Shell scripting and automation.

# 🗁 Basic Request Examples

### 🖆 Simple GET Request

```bash
curl https://example.com
```

### 🖆 Display Only Response Headers

```bash
curl -I https://example.com
```

### 🖆 Display Response Headers and Body

```bash
curl -i https://example.com
```

### 🖆 Follow Redirects

```bash
curl -L https://example.com
```

### 🖆 Save Response to a File

```bash
curl -o response.html https://example.com
```

### 🖆 Display HTTP Status Code

```bash
curl -sS -o /dev/null \
  -w "%{http_code}\n" \
  https://example.com
```

### 🖆 Display Response Time

```bash
curl -sS -o /dev/null \
  -w "Total time: %{time_total}s\n" \
  https://example.com
```

### 🖆 Display Detailed Transfer Information

```bash
curl -sS -o /dev/null \
  -w "HTTP: %{http_code}\nDNS: %{time_namelookup}s\nConnect: %{time_connect}s\nTLS: %{time_appconnect}s\nTotal: %{time_total}s\n" \
  https://example.com
```

# 🗁 HTTP Method Examples

### 🖆 GET Request

```bash
curl -X GET https://api.example.com/users
```

### 🖆 POST Request

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John","email":"john@example.com"}'
```

### 🖆 PUT Request

```bash
curl -X PUT https://api.example.com/users/10 \
  -H "Content-Type: application/json" \
  -d '{"name":"John Updated","email":"john@example.com"}'
```

### 🖆 PATCH Request

```bash
curl -X PATCH https://api.example.com/users/10 \
  -H "Content-Type: application/json" \
  -d '{"name":"John Updated"}'
```

### 🖆 DELETE Request

```bash
curl -X DELETE https://api.example.com/users/10
```

### 🖆 HEAD Request

```bash
curl -I https://api.example.com/users
```

### 🖆 OPTIONS Request

```bash
curl -X OPTIONS https://api.example.com/users \
  -i
```

# 🗁 JSON API Examples

### 🖆 Send JSON Data

```bash
curl https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice","email":"alice@example.com"}'
```

### 🖆 Send JSON from a File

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
curl https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d @user.json
```

### 🖆 Pretty-Print JSON Response

```bash
curl -sS https://api.example.com/users | jq .
```

### 🖆 Extract Specific JSON Fields

```bash
curl -sS https://api.example.com/users/10 |
jq -r '.name'
```

### 🖆 Extract Multiple Fields

```bash
curl -sS https://api.example.com/users/10 |
jq '{name, email, role}'
```

### 🖆 Handle JSON Arrays

```bash
curl -sS https://api.example.com/users |
jq '.[] | {id, name}'
```

### 🖆 Check Whether a JSON Response Contains Data

```bash
curl -sS https://api.example.com/users |
jq 'length'
```

# 🗁 Authentication Examples

### 🖆 Basic Authentication

```bash
curl -u username:password \
  https://api.example.com/profile
```

For interactive password entry:

```bash
curl -u username \
  https://api.example.com/profile
```

### 🖆 Bearer Token Authentication

```bash
curl https://api.example.com/profile \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### 🖆 API Key Authentication

```bash
curl https://api.example.com/data \
  -H "X-API-Key: YOUR_API_KEY"
```

### 🖆 API Key in Query Parameters

```bash
curl "https://api.example.com/data?api_key=YOUR_API_KEY"
```

Avoid placing secrets in URLs when a secure header-based authentication method is supported. URLs may be recorded in logs and other systems.

### 🖆 Digest Authentication

```bash
curl --digest \
  -u username:password \
  https://api.example.com/protected
```

### 🖆 Use a Token from an Environment Variable

```bash
export API_TOKEN="your-access-token"

curl https://api.example.com/profile \
  -H "Authorization: Bearer $API_TOKEN"
```

Remove the variable when it is no longer needed:

```bash
unset API_TOKEN
```

# 🗁 Request Header Examples

### 🖆 Custom User-Agent

```bash
curl https://api.example.com \
  -A "MyApplication/1.0"
```

### 🖆 Custom Accept Header

```bash
curl https://api.example.com \
  -H "Accept: application/json"
```

### 🖆 Multiple Headers

```bash
curl https://api.example.com \
  -H "Accept: application/json" \
  -H "X-Client: MyApplication" \
  -H "X-Request-ID: req-12345"
```

### 🖆 Custom Referer

```bash
curl https://example.com \
  -e "https://google.com"
```

### 🖆 Display Response Headers

```bash
curl -sS -D response-headers.txt \
  -o response-body.json \
  https://api.example.com/data
```

### 🖆 Save Headers and Body Separately

```bash
curl -sS \
  -D headers.txt \
  -o body.json \
  https://api.example.com/data
```

# 🗁 Form Submission Examples

### 🖆 Submit URL-Encoded Form Data

```bash
curl -X POST https://api.example.com/login \
  --data-urlencode "username=alice" \
  --data-urlencode "password=secret"
```

### 🖆 Submit Multiple Form Fields

```bash
curl -X POST https://api.example.com/register \
  -F "name=Alice" \
  -F "email=alice@example.com" \
  -F "role=developer"
```

### 🖆 Upload a File

```bash
curl -X POST https://api.example.com/upload \
  -F "file=@document.pdf"
```

### 🖆 Upload Multiple Files

```bash
curl https://api.example.com/upload \
  -F "documents[]=@file1.pdf" \
  -F "documents[]=@file2.pdf"
```

### 🖆 Upload a File with Additional Fields

```bash
curl https://api.example.com/upload \
  -F "title=Project Report" \
  -F "category=documents" \
  -F "file=@report.pdf"
```

# 🗁 File Download Examples

### 🖆 Download a File

```bash
curl -O https://example.com/archive.zip
```

### 🖆 Save with a Custom Filename

```bash
curl -o backup.zip https://example.com/archive.zip
```

### 🖆 Follow Redirects During Download

```bash
curl -L -O https://example.com/archive.zip
```

### 🖆 Resume an Interrupted Download

```bash
curl -C - -O https://example.com/archive.zip
```

### 🖆 Show Download Progress

```bash
curl -# -O https://example.com/archive.zip
```

### 🖆 Download Only if the File Has Changed

```bash
curl -z local-file.zip \
  -o local-file.zip \
  https://example.com/archive.zip
```

The `-z` option uses a modification-time condition. It does not perform a content comparison.

# 🗁 Cookie and Session Examples

### 🖆 Save Cookies

```bash
curl -c cookies.txt \
  https://example.com/login
```

### 🖆 Send Saved Cookies

```bash
curl -b cookies.txt \
  https://example.com/dashboard
```

### 🖆 Save and Reuse Cookies

```bash
curl -c cookies.txt -b cookies.txt \
  -L https://example.com/login
```

### 🖆 Send a Custom Cookie

```bash
curl https://example.com \
  -H "Cookie: session_id=abc123"
```

### 🖆 Inspect Response Cookies

```bash
curl -i https://example.com
```

Look for `Set-Cookie` headers in the response.

# 🗁 Redirect and Response Handling

### 🖆 Follow Redirects

```bash
curl -L https://example.com
```

### 🖆 Limit Redirects

```bash
curl -L --max-redirs 5 \
  https://example.com
```

### 🖆 Fail on HTTP Error Responses

```bash
curl -f https://api.example.com/data
```

### 🖆 Show Errors Without Progress Output

```bash
curl -sS https://api.example.com/data
```

### 🖆 Fail and Show Error Details

```bash
curl -fsS https://api.example.com/data
```

### 🖆 Display Response Code and Content Type

```bash
curl -sS -o /dev/null \
  -w "Status: %{http_code}\nContent-Type: %{content_type}\n" \
  https://api.example.com/data
```

### 🖆 Capture the Final Response Headers

```bash
curl -sS -L \
  -D response-headers.txt \
  -o response-body.txt \
  https://example.com
```

The header file may contain headers from multiple redirect responses.

# 🗁 Timeout and Retry Examples

### 🖆 Set Connection Timeout

```bash
curl --connect-timeout 10 \
  https://api.example.com
```

### 🖆 Set Maximum Execution Time

```bash
curl --max-time 30 \
  https://api.example.com
```

### 🖆 Retry Failed Requests

```bash
curl --retry 3 \
  https://api.example.com
```

### 🖆 Retry with Delay

```bash
curl --retry 3 \
  --retry-delay 2 \
  https://api.example.com
```

### 🖆 Retry with Maximum Time

```bash
curl --retry 5 \
  --retry-max-time 60 \
  https://api.example.com
```

### 🖆 Retry Selected HTTP Status Codes

```bash
curl --retry 3 \
  --retry-all-errors \
  https://api.example.com
```

`--retry-all-errors` retries a broad range of failures. Use it carefully, especially with non-idempotent operations such as payment or order creation.

# 🗁 Proxy and TLS Examples

### 🖆 Use an HTTP Proxy

```bash
curl --proxy http://proxy.example.com:8080 \
  https://example.com
```

### 🖆 Use a SOCKS5 Proxy

```bash
curl --proxy socks5h://127.0.0.1:1080 \
  https://example.com
```

### 🖆 Bypass Proxy

```bash
curl --noproxy "*" \
  https://example.com
```

### 🖆 Use a Private CA Certificate

```bash
curl --cacert company-ca.pem \
  https://api.internal.example.com
```

### 🖆 Use Mutual TLS

```bash
curl \
  --cert client.crt \
  --key client.key \
  --cacert server-ca.pem \
  https://api.example.com/secure
```

### 🖆 Require TLS 1.3

```bash
curl --tlsv1.3 \
  https://example.com
```

# 🗁 API Testing Examples

### 🖆 Check API Availability

```bash
curl -sS -o /dev/null \
  -w "HTTP Status: %{http_code}\n" \
  https://api.example.com/health
```

### 🖆 Test a Login Endpoint

```bash
curl -X POST https://api.example.com/login \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"secret"}'
```

### 🖆 Test a Protected Endpoint

```bash
curl https://api.example.com/profile \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### 🖆 Create a Resource

```bash
curl -X POST https://api.example.com/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Keyboard","price":50}'
```

### 🖆 Retrieve a Resource

```bash
curl https://api.example.com/products/100
```

### 🖆 Update a Resource

```bash
curl -X PATCH https://api.example.com/products/100 \
  -H "Content-Type: application/json" \
  -d '{"price":45}'
```

### 🖆 Delete a Resource

```bash
curl -X DELETE https://api.example.com/products/100
```

### 🖆 Test CORS Preflight

```bash
curl -i -X OPTIONS https://api.example.com/data \
  -H "Origin: https://frontend.example.com" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: Content-Type, Authorization"
```

Inspect the response for headers such as:

* `Access-Control-Allow-Origin`
* `Access-Control-Allow-Methods`
* `Access-Control-Allow-Headers`
* `Access-Control-Allow-Credentials`

# 🗁 Debugging Examples

### 🖆 Enable Verbose Output

```bash
curl -v https://example.com
```

### 🖆 Enable Trace Output

```bash
curl --trace trace.log \
  https://example.com
```

### 🖆 Trace with Timestamps

```bash
curl --trace-time \
  --trace trace.log \
  https://example.com
```

Trace output can contain credentials, cookies, and other sensitive information. Protect trace files and redact them before sharing.

### 🖆 Resolve a Hostname to a Specific IP

```bash
curl --resolve example.com:443:203.0.113.10 \
  https://example.com
```

This is useful for testing a specific server while retaining the original hostname for HTTP and TLS hostname verification.

### 🖆 Connect to a Specific Interface

```bash
curl --interface eth0 \
  https://example.com
```

### 🖆 Set a Custom Host Header

```bash
curl https://203.0.113.10/ \
  -H "Host: example.com"
```

For HTTPS, changing only the HTTP `Host` header does not change the TLS SNI hostname. Use `--resolve` when testing a particular IP for a named HTTPS host.

### 🖆 Test DNS Resolution Separately

```bash
getent hosts example.com
```

### 🖆 Inspect DNS and Connection Timing

```bash
curl -sS -o /dev/null \
  -w "DNS: %{time_namelookup}s\nConnect: %{time_connect}s\nTLS: %{time_appconnect}s\n" \
  https://example.com
```

# 🗁 Shell Automation Examples

### 🖆 Basic API Health Check

```bash
#!/usr/bin/env bash

URL="https://api.example.com/health"

STATUS=$(curl -sS -o /dev/null \
  -w "%{http_code}" \
  --connect-timeout 5 \
  --max-time 15 \
  "$URL")

if [[ "$STATUS" == "200" ]]; then
    echo "API is healthy"
else
    echo "API health check failed: HTTP $STATUS"
    exit 1
fi
```

This example treats only HTTP 200 as healthy. Adjust the accepted status codes to match the API's health-check contract.

### 🖆 Download with Error Handling

```bash
#!/usr/bin/env bash

URL="https://example.com/archive.zip"
OUTPUT="archive.zip"

if curl -fL --retry 3 \
    --connect-timeout 10 \
    -o "$OUTPUT" "$URL"; then
    echo "Download completed"
else
    echo "Download failed"
    exit 1
fi
```

### 🖆 API Request Using an Environment Token

```bash
#!/usr/bin/env bash

set -euo pipefail

: "${API_TOKEN:?API_TOKEN is required}"

curl -fsS \
  -H "Authorization: Bearer $API_TOKEN" \
  -H "Accept: application/json" \
  https://api.example.com/profile |
jq .
```

### 🖆 Check Multiple Endpoints

```bash
#!/usr/bin/env bash

ENDPOINTS=(
    "https://api.example.com/health"
    "https://api.example.com/users"
    "https://api.example.com/products"
)

for URL in "${ENDPOINTS[@]}"; do
    STATUS=$(curl -sS -o /dev/null \
      -w "%{http_code}" \
      --connect-timeout 5 \
      --max-time 15 \
      "$URL")

    printf "%-45s %s\n" "$URL" "$STATUS"
done
```

### 🖆 Submit JSON from a Shell Variable

```bash
#!/usr/bin/env bash

NAME="Alice"
EMAIL="alice@example.com"

PAYLOAD=$(jq -n \
  --arg name "$NAME" \
  --arg email "$EMAIL" \
  '{name: $name, email: $email}')

curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d "$PAYLOAD"
```

Using `jq` to construct JSON avoids common quoting and escaping problems.

# 🗁 Combining cURL with Other Tools

### 🖆 cURL and jq

```bash
curl -sS https://api.example.com/users |
jq '.[] | select(.active == true) | .name'
```

### 🖆 cURL and grep

```bash
curl -sS https://example.com |
grep -i "welcome"
```

### 🖆 cURL and sed

```bash
curl -sS https://example.com |
sed -n '1,20p'
```

### 🖆 cURL and awk

```bash
curl -sS https://api.example.com/metrics |
awk '{print $1, $2}'
```

### 🖆 cURL and tee

```bash
curl -sS https://api.example.com/users |
tee users.json |
jq .
```

### 🖆 cURL and xargs

```bash
printf '%s\n' \
  https://example.com \
  https://api.example.com/health |
xargs -n 1 curl -sS -O
```

This example uses the remote filename for each URL. Use unique output paths when filenames may collide.

# 🗁 Common cURL Command Patterns

| Requirement | Command pattern |
|---|---|
| GET request | `curl URL` |
| POST request | `curl -X POST URL -d DATA` |
| JSON request | `curl URL -H "Content-Type: application/json" -d DATA` |
| Bearer authentication | `curl URL -H "Authorization: Bearer TOKEN"` |
| Basic authentication | `curl -u USERNAME URL` |
| Follow redirects | `curl -L URL` |
| Save output | `curl -o FILE URL` |
| Download using remote name | `curl -O URL` |
| Show response headers | `curl -i URL` |
| Header-only request | `curl -I URL` |
| Verbose debugging | `curl -v URL` |
| Connection timeout | `curl --connect-timeout 10 URL` |
| Maximum execution time | `curl --max-time 30 URL` |
| Retry request | `curl --retry 3 URL` |
| Use proxy | `curl -x PROXY URL` |
| Use custom CA | `curl --cacert CA_FILE URL` |
| Use client certificate | `curl --cert CERT --key KEY URL` |

# 🗁 Common Mistakes

### 🖆 Forgetting to Follow Redirects

Some endpoints redirect requests to another URL.

Incorrect:

```bash
curl -O https://example.com/download
```

Improved:

```bash
curl -fL -O https://example.com/download
```

### 🖆 Sending JSON Without Content-Type

Incorrect:

```bash
curl -X POST https://api.example.com/users \
  -d '{"name":"Alice"}'
```

Improved:

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice"}'
```

### 🖆 Confusing `-i` and `-I`

* `-i` includes response headers with the response body.
* `-I` requests headers only, normally using HEAD.

### 🖆 Ignoring HTTP Error Responses

By default, cURL can successfully complete a transfer even when the server returns an HTTP error status.

Use:

```bash
curl -fS https://api.example.com/data
```

### 🖆 Repeating Non-Idempotent Requests

Automatically retrying a POST request can create duplicate resources if the server processes the request but the response is lost.

Use idempotency keys where supported by the API.

### 🖆 Disabling TLS Verification

Avoid using `-k` as a permanent workaround. Configure the correct CA certificate instead.

### 🖆 Exposing Credentials

Avoid committing tokens, passwords, cookies, or private keys to source control.

# 🗁 Best Practices

* Use `-sS` for clean output while retaining error messages.
* Use `-f` when HTTP error responses should cause a nonzero exit status.
* Use `-L` when redirects are expected.
* Set connection and total timeouts in automation.
* Use `--retry` only when retrying is safe for the operation.
* Prefer environment variables or secret-management systems for credentials.
* Use `jq` for JSON processing.
* Use `--data-urlencode` for URL-encoded values.
* Use `--cacert` for private certificate authorities.
* Keep TLS verification enabled.
* Store reusable options in cURL configuration files.
* Quote URLs and shell variables.
* Use `--fail-with-body` when available and when the error response body is useful.
* Inspect verbose or trace output when troubleshooting.
* Protect logs and downloaded files that contain sensitive data.
* Check exit codes in scripts rather than relying only on printed output.

# 🗁 Exercises

### 🖆 Beginner

* Make a GET request to a public website.
* Display response headers.
* Save an HTML response to a file.
* Follow a redirect.
* Display the HTTP status code.
* Submit a JSON POST request.

### 🖆 Intermediate

* Authenticate using a bearer token.
* Upload a file using multipart form data.
* Save and reuse cookies.
* Download a large file and resume an interrupted transfer.
* Extract JSON fields using `jq`.
* Test an API endpoint with connection and execution timeouts.

### 🖆 Advanced

* Write a Bash API health-check script.
* Check several API endpoints and report their status codes.
* Test an API through an authenticated proxy.
* Configure a private CA certificate.
* Implement an mTLS request.
* Build a reusable API testing script that reads credentials from environment variables.

# 🗁 Knowledge Check

* What is the difference between `-i` and `-I`?
* Why is `-L` useful when downloading files?
* How do you send JSON data to an API?
* How can you extract JSON fields from a response?
* What is the difference between `-o` and `-O`?
* How do you authenticate using a bearer token?
* How can you reuse cookies across requests?
* What is the purpose of `--connect-timeout`?
* Why should automatic retries be used carefully with POST requests?
* How can you test an HTTPS service using a private CA?
* How do you inspect DNS, connection, and TLS timing?
* How can cURL be integrated into a Bash automation script?

# 🗁 References

* [cURL Official Documentation](https://curl.se/docs/)
* [cURL Manual](https://curl.se/docs/manpage.html)
* [cURL Tutorial](https://curl.se/docs/tutorial.html)
* [cURL FAQ](https://curl.se/docs/faq.html)
* [cURL HTTP Scripting](https://curl.se/docs/httpscripting.html)
* [jq Manual](https://jqlang.org/manual/)
* [Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
