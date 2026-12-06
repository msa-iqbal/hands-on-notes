# cURL Cookies

Cookies are small pieces of data that web servers send to clients and that clients return in subsequent HTTP requests.

They are commonly used for:

* User authentication and session management.
* Maintaining login sessions.
* Storing user preferences.
* Tracking application state.
* Supporting shopping carts.
* Managing application workflows.

HTTP is stateless by default. Cookies allow web applications to associate multiple HTTP requests with the same client or session.

cURL supports cookie handling through several options, including:

* `-b` or `--cookie`
* `-c` or `--cookie-jar`
* `-j` or `--junk-session-cookies`
* `-D` or `--dump-header`

# 🗁 How HTTP Cookies Work

A server sends cookies through the `Set-Cookie` response header.

Example:

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; Path=/; HttpOnly; Secure; SameSite=Lax
Content-Type: text/html
```

The client stores the cookie and sends it back through the `Cookie` request header when applicable.

Example:

```http
GET /dashboard HTTP/1.1
Host: example.com
Cookie: session_id=abc123
```

The server uses the cookie to identify the associated session.

# 🗁 Cookie Request-Response Lifecycle

```mermaid
sequenceDiagram
    participant C as cURL Client
    participant S as Web Server
    C->>S: Initial HTTP request
    S-->>C: Response with Set-Cookie
    C->>C: Store cookie
    C->>S: Subsequent request with Cookie
    S->>S: Validate session
    S-->>C: Return requested resource
```

# 🗁 The `Set-Cookie` Header

The `Set-Cookie` header instructs a client to store a cookie.

Example:

```http
Set-Cookie: session_id=abc123; Path=/; HttpOnly; Secure; SameSite=Lax
```

Common cookie attributes:

| Attribute | Purpose |
|---|---|
| `Expires` | Specifies an expiration date |
| `Max-Age` | Specifies the cookie lifetime in seconds |
| `Domain` | Controls the domains to which the cookie applies |
| `Path` | Controls the URL paths to which the cookie applies |
| `Secure` | Restricts transmission to secure connections |
| `HttpOnly` | Prevents access through browser JavaScript APIs |
| `SameSite` | Controls cross-site cookie sending behavior |
| `Partitioned` | Enables partitioned cookie storage in supporting clients |

Example:

```http
Set-Cookie: theme=dark; Max-Age=86400; Path=/; Secure; SameSite=Lax
```

This cookie is configured with a one-day lifetime.

# 🗁 The `Cookie` Request Header

The `Cookie` header sends stored cookie name-value pairs to the server.

Example:

```http
Cookie: session_id=abc123; theme=dark
```

Unlike `Set-Cookie`, the request header does not include cookie attributes such as `Secure`, `HttpOnly`, or `SameSite`.

Those attributes control how the client stores and sends the cookie.

# 🗁 Inspecting Cookies with cURL

Use the `-i` option to display response headers, including `Set-Cookie`.

```bash
curl -i https://example.com
```

Example response:

```http
HTTP/2 200
content-type: text/html
set-cookie: session_id=abc123; Path=/; HttpOnly; Secure; SameSite=Lax

<!doctype html>
<html>
...
```

Use `-v` to inspect request and response details:

```bash
curl -v https://example.com
```

Verbose output can show cookie-related headers exchanged between the client and server.

# 🗁 Sending Cookies with `-b`

The `-b` or `--cookie` option sends cookies with a request.

Basic syntax:

```bash
curl -b "name=value" https://example.com
```

Example:

```bash
curl -b "session_id=abc123" \
  https://example.com/dashboard
```

cURL sends a request header similar to:

```http
Cookie: session_id=abc123
```

You can send multiple cookies:

```bash
curl -b "session_id=abc123; theme=dark" \
  https://example.com/dashboard
```

The server must recognize the cookie names and values for them to have any effect.

# 🗁 Sending Cookies Using a File

The `-b` option can also read cookies from a cookie file.

```bash
curl -b cookies.txt \
  https://example.com/dashboard
```

cURL supports the Netscape cookie file format, commonly used by browsers and command-line tools.

Example `cookies.txt`:

```text
# Netscape HTTP Cookie File
example.com FALSE / TRUE 1798761600 session_id abc123
example.com FALSE / FALSE 0 theme dark
```

The fields represent:

| Field | Description |
|---|---|
| Domain | Cookie domain |
| Include subdomains | Whether the cookie applies to subdomains |
| Path | Cookie path |
| Secure | Whether HTTPS is required |
| Expiration | Expiration time as Unix timestamp |
| Name | Cookie name |
| Value | Cookie value |

The file must follow the expected tab-separated format.

# 🗁 Saving Cookies with `-c`

Use `-c` or `--cookie-jar` to save cookies received from the server.

```bash
curl -c cookies.txt \
  https://example.com
```

cURL writes applicable cookies to the specified file.

Example workflow:

```mermaid
flowchart TD
    A["Send initial request"] --> B["Server returns Set-Cookie"]
    B --> C["cURL processes cookies"]
    C --> D["Save cookies with -c"]
    D --> E["cookies.txt"]
    E --> F["Reuse cookies with -b"]
    F --> G["Send authenticated or stateful request"]
```

# 🗁 Combining `-b` and `-c`

You can read cookies from a file and write updated cookies to the same file.

```bash
curl -b cookies.txt \
  -c cookies.txt \
  https://example.com/dashboard
```

This allows cURL to:

* Read existing cookies.
* Send applicable cookies.
* Process new `Set-Cookie` headers.
* Update the cookie jar.

This is useful when maintaining a session across multiple requests.

# 🗁 Login and Session Management

Many web applications create a session cookie after successful login.

A typical workflow:

1. Submit login credentials.
2. Receive a session cookie.
3. Store the cookie.
4. Reuse it for authenticated requests.
5. Log out or allow the session to expire.

Example login request:

```bash
curl -c cookies.txt \
  -X POST https://example.com/login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "username=alice" \
  --data-urlencode "password=$PASSWORD"
```

The server may return:

```http
Set-Cookie: session_id=abc123; Path=/; HttpOnly; Secure; SameSite=Lax
```

Use the stored cookie to access a protected page:

```bash
curl -b cookies.txt \
  https://example.com/dashboard
```

The session cookie allows the server to associate the request with the previously authenticated session.

The exact login endpoint, form fields, CSRF requirements, and session behavior depend on the application.

# 🗁 Maintaining a Session Across Requests

You can reuse the same cookie jar for multiple requests.

```bash
# Login
curl -c cookies.txt \
  -X POST https://example.com/login \
  --data-urlencode "username=alice" \
  --data-urlencode "password=$PASSWORD"

# Access dashboard
curl -b cookies.txt -c cookies.txt \
  https://example.com/dashboard

# Access profile
curl -b cookies.txt -c cookies.txt \
  https://example.com/profile

# Access settings
curl -b cookies.txt -c cookies.txt \
  https://example.com/settings
```

For a multi-step workflow, keep the cookie jar consistent across requests.

# 🗁 Session Cookies and Persistent Cookies

Cookies can have different lifetimes.

**Session cookies**

* Usually have no explicit `Expires` or `Max-Age`.
* Are generally intended to last for a browser session.
* Are commonly used for temporary authentication state.

**Persistent cookies**

* Have an `Expires` or `Max-Age` attribute.
* Can remain stored beyond the current session.
* Are commonly used for preferences and persistent login functionality.

Example session cookie:

```http
Set-Cookie: session_id=abc123; Path=/; HttpOnly; Secure
```

Example persistent cookie:

```http
Set-Cookie: remember_me=xyz789; Max-Age=2592000; Path=/; Secure; HttpOnly
```

The actual lifetime and storage behavior depend on the client.

# 🗁 Handling Session Cookies with `-j`

The `-j` or `--junk-session-cookies` option discards session cookies when reading a cookie file.

```bash
curl -j -b cookies.txt \
  https://example.com/dashboard
```

This is useful when you want to ignore session cookies stored in a cookie jar while retaining applicable persistent cookies.

Important distinction:

* `-j` does not disable all cookies.
* It affects session cookies loaded from a cookie file.
* It does not mean that cURL refuses to receive new cookies.

# 🗁 Dumping Response Headers with `-D`

The `-D` or `--dump-header` option saves response headers to a file.

```bash
curl -D headers.txt \
  https://example.com
```

Inspect the headers:

```bash
cat headers.txt
```

Example:

```http
HTTP/2 200
content-type: text/html
set-cookie: session_id=abc123; Path=/; HttpOnly; Secure
```

This is useful for debugging cookie attributes and server responses.

You can combine header dumping with cookie storage:

```bash
curl -D headers.txt \
  -c cookies.txt \
  https://example.com
```

The response headers and cookies are saved separately.

# 🗁 Cookies with Redirects

Some applications redirect clients after login.

Use `-L` or `--location` to follow redirects:

```bash
curl -L \
  -c cookies.txt \
  https://example.com/login
```

For a login request:

```bash
curl -L \
  -c cookies.txt \
  -X POST https://example.com/login \
  --data-urlencode "username=alice" \
  --data-urlencode "password=$PASSWORD"
```

For subsequent requests:

```bash
curl -b cookies.txt \
  https://example.com/dashboard
```

Be careful when combining redirects with custom methods and request bodies. cURL's handling of request methods across redirects depends on the response status and options. For example, `--post301`, `--post302`, and `--post303` can modify the default method behavior for specific redirect responses.

Do not assume that credentials or sensitive custom headers should be forwarded to another host. Review redirect destinations and cURL's credential-forwarding behavior.

# 🗁 Cookies and CSRF Protection

Many web applications use Cross-Site Request Forgery (CSRF) protection.

A typical application may require:

* A session cookie.
* A CSRF token.
* A matching CSRF request header or form field.

Example:

```bash
curl -b cookies.txt \
  -c cookies.txt \
  -X POST https://example.com/profile \
  -H "Content-Type: application/json" \
  -H "X-CSRF-Token: YOUR_CSRF_TOKEN" \
  -d '{
    "display_name": "Alice"
  }'
```

Some applications provide the CSRF token in an HTML form or a separate response header.

You may need to retrieve the token before submitting the protected request.

Example workflow:

```mermaid
sequenceDiagram
    participant C as cURL
    participant S as Web Server
    C->>S: Request login page
    S-->>C: HTML form and session cookie
    C->>C: Store session cookie
    C->>S: Submit credentials and CSRF token
    S-->>C: Authentication response and updated cookie
    C->>S: Submit protected request with cookie and CSRF token
    S->>S: Validate session and CSRF token
    S-->>C: Return result
```

The exact CSRF implementation depends on the application framework and security configuration.

# 🗁 Cookie Domain and Path

Cookie attributes determine where a cookie is applicable.

Example:

```http
Set-Cookie: session_id=abc123; Domain=example.com; Path=/admin; Secure
```

This cookie is configured for the specified domain and `/admin` path.

Common rules:

* A cookie without a `Domain` attribute is generally host-only.
* A cookie with an applicable `Domain` attribute can be sent to matching subdomains.
* `Path` limits the request paths for which the cookie is applicable.
* `Secure` restricts cookie transmission to secure connections.

cURL's cookie engine processes cookie scope according to cookie rules. A manually supplied `Cookie` header does not provide the same automatic cookie management and scope handling.

# 🗁 Cookie Expiration

Cookies may expire through `Expires` or `Max-Age`.

Example:

```http
Set-Cookie: session_id=abc123; Max-Age=3600; Path=/; Secure
```

This cookie has a configured lifetime of one hour.

When both `Max-Age` and `Expires` are present, `Max-Age` takes precedence under modern cookie specifications.

A cookie jar can contain expiration timestamps.

Inspect the file:

```bash
cat cookies.txt
```

Expired cookies are not treated as valid persistent cookies by cURL's cookie engine.

# 🗁 Deleting Cookies

You can remove a cookie by receiving a new `Set-Cookie` header that expires it.

Example:

```http
Set-Cookie: session_id=; Max-Age=0; Path=/; Secure; HttpOnly
```

The server instructs the client to remove the applicable cookie.

A logout request may look like:

```bash
curl -b cookies.txt \
  -c cookies.txt \
  -X POST https://example.com/logout
```

The server should invalidate the session and expire the corresponding cookie.

To remove the local cookie jar:

```bash
rm -f cookies.txt
```

Deleting the local file does not invalidate the server-side session. The server may continue to recognize the session until it expires or is explicitly revoked.

# 🗁 Cookie File Permissions

Cookie files can contain session identifiers and other sensitive information.

Restrict access to the cookie jar:

```bash
touch cookies.txt
chmod 600 cookies.txt
```

Create a protected temporary directory:

```bash
COOKIE_DIR=$(mktemp -d)
chmod 700 "$COOKIE_DIR"

COOKIE_JAR="$COOKIE_DIR/cookies.txt"
```

Use the protected cookie jar:

```bash
curl -c "$COOKIE_JAR" \
  https://example.com
```

Clean up when finished:

```bash
rm -rf "$COOKIE_DIR"
```

Use a carefully controlled directory and avoid deleting paths that could contain unrelated data.

# 🗁 Cookie Security Attributes

| Attribute | Security purpose |
|---|---|
| `Secure` | Restricts transmission to HTTPS connections |
| `HttpOnly` | Prevents JavaScript access through browser cookie APIs |
| `SameSite=Strict` | Restricts cookie sending in cross-site contexts |
| `SameSite=Lax` | Allows cookies in certain cross-site navigation contexts |
| `SameSite=None` | Allows cross-site cookie use; requires `Secure` in modern browsers |
| `Path` | Limits cookie applicability to matching paths |
| `Domain` | Controls domain applicability |
| `Max-Age` | Defines cookie lifetime |
| `Expires` | Defines cookie expiration date |
| `Partitioned` | Enables partitioned cookie storage in supporting browsers |

These attributes primarily describe browser cookie behavior. cURL is not a browser and does not enforce every browser security policy, particularly browser-specific restrictions involving SameSite and partitioned storage.

# 🗁 Cookies and Multiple Domains

A cookie is associated with its domain and path.

For example:

```http
Set-Cookie: session_id=abc123; Domain=example.com; Path=/; Secure
```

The cookie may apply to matching hosts under `example.com`, subject to cookie domain rules.

A cookie scoped to `api.example.com` should not automatically be treated as applicable to unrelated hosts.

When making requests to multiple domains, use cURL's cookie engine rather than manually copying session cookies between unrelated services.

# 🗁 Troubleshooting Cookie Problems

**Cookie is not being saved**

Possible causes:

* The server did not send a `Set-Cookie` header.
* The cookie was rejected due to invalid attributes.
* The cookie jar path is incorrect.
* The directory is not writable.
* The response did not contain a cookie applicable to the request.

Inspect response headers:

```bash
curl -i -c cookies.txt \
  https://example.com
```

**Cookie is not being sent**

Possible causes:

* The cookie file is missing.
* The cookie is expired.
* The domain does not match.
* The request path does not match.
* The cookie requires HTTPS.
* The cookie file has an invalid format.

Inspect the cookie jar:

```bash
cat cookies.txt
```

Use verbose mode:

```bash
curl -v -b cookies.txt \
  https://example.com/dashboard
```

**Login succeeds but dashboard returns 401**

Possible causes:

* The session cookie was not saved.
* The subsequent request did not load the cookie jar.
* The session expired.
* The application requires a CSRF token.
* The application requires additional cookies.
* The login workflow depends on JavaScript or another authentication step.

Try using the same cookie jar across requests:

```bash
curl -c cookies.txt \
  -X POST https://example.com/login \
  --data-urlencode "username=alice" \
  --data-urlencode "password=$PASSWORD"

curl -b cookies.txt -c cookies.txt \
  https://example.com/dashboard
```

**Cookie file is empty**

Check whether the server actually sent a cookie:

```bash
curl -D - \
  -o /dev/null \
  https://example.com
```

Look for `Set-Cookie` in the response headers.

**Redirect causes unexpected behavior**

Inspect the redirect chain:

```bash
curl -v -L \
  -c cookies.txt \
  https://example.com/login
```

Check the response status codes, `Location` headers, and cookie attributes.

# 🗁 Practical Cookie Workflows

**Save cookies from a website**

```bash
curl -c cookies.txt \
  https://example.com
```

**Reuse saved cookies**

```bash
curl -b cookies.txt \
  https://example.com/dashboard
```

**Read and update the same cookie jar**

```bash
curl -b cookies.txt \
  -c cookies.txt \
  https://example.com/dashboard
```

**Send a manually specified cookie**

```bash
curl https://example.com/profile \
  -b "session_id=abc123"
```

**Save response headers**

```bash
curl -D headers.txt \
  -c cookies.txt \
  https://example.com
```

**Follow redirects and save cookies**

```bash
curl -L \
  -c cookies.txt \
  https://example.com
```

**Use cookies with an authenticated API**

```bash
curl -b cookies.txt \
  -H "Accept: application/json" \
  https://api.example.com/profile
```

# 🗁 Complete Session Automation Example

The following Bash script demonstrates a basic login and dashboard request workflow.

```bash
#!/usr/bin/env bash

set -euo pipefail

BASE_URL="https://example.com"
COOKIE_DIR=$(mktemp -d)
COOKIE_JAR="$COOKIE_DIR/cookies.txt"

cleanup() {
    rm -rf "$COOKIE_DIR"
}

trap cleanup EXIT

read -r -p "Username: " USERNAME
read -r -s -p "Password: " PASSWORD
printf '\n'

printf '%s\n' "Logging in..."

curl -fsS \
    -c "$COOKIE_JAR" \
    -X POST "$BASE_URL/login" \
    --data-urlencode "username=$USERNAME" \
    --data-urlencode "password=$PASSWORD" \
    -o /dev/null

unset PASSWORD

printf '%s\n' "Requesting dashboard..."

curl -fsS \
    -b "$COOKIE_JAR" \
    -c "$COOKIE_JAR" \
    "$BASE_URL/dashboard"

printf '\n%s\n' "Workflow completed."
```

This example assumes that the application accepts a conventional form-based login and does not require additional CSRF tokens, JavaScript execution, or interactive authentication.

# 🗁 Best Practices

* Use HTTPS when transmitting cookies.
* Protect cookie files because they may contain reusable session credentials.
* Use restrictive file permissions.
* Avoid committing cookie jars to source control.
* Do not expose session identifiers in logs or terminal output.
* Use `-b` to send cookies and `-c` to store updated cookies.
* Reuse a single cookie jar throughout a multi-request session.
* Inspect `Set-Cookie` when debugging session problems.
* Understand domain, path, and expiration attributes.
* Do not assume deleting a local cookie invalidates the server-side session.
* Follow the application's CSRF protection requirements.
* Avoid manually forwarding session cookies to unrelated domains.
* Remove temporary cookie files when the workflow finishes.
* Use short-lived sessions and server-side session invalidation where appropriate.

# 🗁 Exercises

**Beginner**

* Inspect a website's `Set-Cookie` response headers.
* Save cookies using `-c`.
* Reuse saved cookies using `-b`.
* Send a manually specified cookie.
* Inspect a cookie jar's contents.

**Intermediate**

* Simulate a form-based login using a cookie jar.
* Access multiple pages while maintaining the same session.
* Save response headers using `-D`.
* Follow redirects while storing cookies.
* Compare session cookies and persistent cookies.

**Advanced**

* Create a Bash script that logs in and accesses a protected endpoint.
* Build a multi-step API workflow using a shared cookie jar.
* Implement a workflow that retrieves and submits a CSRF token.
* Investigate cookie domain and path matching.
* Diagnose a session failure using verbose output and response headers.
* Implement secure temporary cookie storage with automatic cleanup.

# 🗁 References

* [curl Manual — `--cookie`](https://curl.se/docs/manpage.html#-b)
* [curl Manual — `--cookie-jar`](https://curl.se/docs/manpage.html#-c)
* [curl Manual — `--junk-session-cookies`](https://curl.se/docs/manpage.html#-j)
* [curl Manual — `--dump-header`](https://curl.se/docs/manpage.html#-D)
* [curl Documentation — HTTP Cookies](https://curl.se/docs/http-cookies.html)
* [MDN — HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)
* [MDN — Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
* [MDN — Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cookie)
* [RFC 6265 — HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265)
* [RFC 6265bis — Cookies: HTTP State Management Mechanism](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/)
