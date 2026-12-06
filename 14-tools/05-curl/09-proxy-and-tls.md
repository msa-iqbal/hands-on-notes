# cURL Proxy and TLS

cURL supports HTTP, HTTPS, SOCKS, and other proxy protocols. It also provides extensive options for configuring TLS connections, validating certificates, selecting client certificates, and troubleshooting secure communication.

Proxy and TLS configuration is essential when working with:

* Corporate networks and restricted internet access.
* Reverse proxies and API gateways.
* Private APIs and internal services.
* HTTPS certificate validation.
* Mutual TLS (mTLS) authentication.
* Secure file transfers.
* Network debugging and security testing.

This document covers proxy configuration, TLS fundamentals, certificate validation, client authentication, and practical troubleshooting.

# 🗁 Proxy Fundamentals

A proxy server acts as an intermediary between a client and a destination server.

Instead of connecting directly to the destination, cURL sends its request through the configured proxy.

### 🖆 Proxy Request Flow

```mermaid
flowchart LR
    A["cURL Client"] --> B["Proxy Server"]
    B --> C["Destination Server"]
    C --> B
    B --> A
```

Common reasons to use a proxy include:

* Enforcing organizational network policies.
* Accessing external services through a controlled gateway.
* Routing traffic through a different network.
* Inspecting HTTP traffic in authorized debugging environments.
* Accessing services available only through an internal proxy.

### 🖆 Proxy Types

| Proxy type | Description |
|---|---|
| HTTP | Handles HTTP proxy requests |
| HTTPS | Connects to a proxy using TLS |
| SOCKS4 | SOCKS proxy protocol version 4 |
| SOCKS4a | SOCKS4 with proxy-side hostname resolution |
| SOCKS5 | SOCKS proxy protocol version 5 |
| SOCKS5-hostname | SOCKS5 with proxy-side hostname resolution |

# 🗁 Basic Proxy Configuration

### 🖆 HTTP Proxy

Use `-x` or `--proxy` to specify a proxy server.

```bash
curl -x http://proxy.example.com:8080 \
  https://api.example.com
```

Equivalent long option:

```bash
curl --proxy http://proxy.example.com:8080 \
  https://api.example.com
```

### 🖆 Proxy with an IP Address

```bash
curl -x http://192.168.1.100:8080 \
  https://example.com
```

### 🖆 Proxy with a Different Port

```bash
curl --proxy http://proxy.example.com:3128 \
  https://example.com
```

### 🖆 Proxy for HTTP Requests

```bash
curl -x http://proxy.example.com:8080 \
  http://example.com
```

### 🖆 Proxy for HTTPS Requests

```bash
curl -x http://proxy.example.com:8080 \
  https://example.com
```

For HTTPS destinations, cURL typically uses the HTTP `CONNECT` method to establish a tunnel through an HTTP proxy.

# 🗁 Proxy Authentication

Some proxy servers require authentication before allowing requests.

### 🖆 Basic Proxy Authentication

Use `-U` or `--proxy-user`.

```bash
curl -x http://proxy.example.com:8080 \
  -U username:password \
  https://example.com
```

Equivalent:

```bash
curl --proxy http://proxy.example.com:8080 \
  --proxy-user username:password \
  https://example.com
```

### 🖆 Prompt for the Proxy Password

Avoid writing the password directly in the command:

```bash
curl -x http://proxy.example.com:8080 \
  -U username \
  https://example.com
```

cURL prompts for the password interactively.

### 🖆 Specify Proxy Authentication Method

Use `--proxy-basic` for HTTP Basic proxy authentication:

```bash
curl --proxy http://proxy.example.com:8080 \
  --proxy-basic \
  --proxy-user username:password \
  https://example.com
```

Other supported proxy authentication options depend on the proxy type and cURL build:

* `--proxy-basic`
* `--proxy-digest`
* `--proxy-negotiate`
* `--proxy-ntlm`
* `--proxy-anyauth`

For example:

```bash
curl --proxy http://proxy.example.com:8080 \
  --proxy-anyauth \
  --proxy-user username:password \
  https://example.com
```

Use the authentication method supported by the proxy server.

# 🗁 SOCKS Proxy Configuration

SOCKS proxies operate differently from HTTP proxies. They can route different types of application traffic and are commonly used for network tunneling.

### 🖆 SOCKS5 Proxy

```bash
curl --proxy socks5://127.0.0.1:1080 \
  https://example.com
```

### 🖆 SOCKS5 with Proxy-Side DNS Resolution

```bash
curl --proxy socks5h://127.0.0.1:1080 \
  https://example.com
```

The `socks5h` scheme asks the SOCKS proxy to resolve the destination hostname.

This is useful when:

* The destination hostname is resolvable only from the proxy network.
* Local DNS resolution should be avoided.
* The proxy is responsible for destination name resolution.

### 🖆 SOCKS4 Proxy

```bash
curl --proxy socks4://127.0.0.1:9050 \
  https://example.com
```

### 🖆 SOCKS4a Proxy

```bash
curl --proxy socks4a://127.0.0.1:9050 \
  https://example.com
```

### 🖆 SOCKS5 Authentication

```bash
curl --proxy socks5://127.0.0.1:1080 \
  --proxy-user username:password \
  https://example.com
```

# 🗁 Proxy Environment Variables

cURL can read proxy configuration from environment variables.

### 🖆 HTTP Proxy

```bash
export http_proxy="http://proxy.example.com:8080"
```

### 🖆 HTTPS Proxy

```bash
export https_proxy="http://proxy.example.com:8080"
```

### 🖆 All Protocols

```bash
export ALL_PROXY="http://proxy.example.com:8080"
```

For SOCKS5:

```bash
export ALL_PROXY="socks5h://127.0.0.1:1080"
```

### 🖆 Remove Proxy Configuration

```bash
unset http_proxy
unset https_proxy
unset ALL_PROXY
```

### 🖆 Inspect Proxy Variables

```bash
env | grep -i proxy
```

### 🖆 Bypass Proxy for Specific Hosts

Use `NO_PROXY` or `no_proxy`.

```bash
export NO_PROXY="localhost,127.0.0.1,.internal.example.com"
```

For example:

```bash
curl https://api.internal.example.com
```

The request can bypass the configured proxy when the hostname matches the bypass list.

### 🖆 Use a Proxy for One Command

```bash
https_proxy="http://proxy.example.com:8080" \
curl https://example.com
```

This environment variable applies only to that command.

### 🖆 Important Environment Variable Behavior

* Proxy environment variable names are case-sensitive on some systems.
* cURL accepts lowercase proxy variables and several uppercase variants.
* The uppercase `HTTP_PROXY` variable is intentionally not accepted by cURL because of security concerns involving CGI environments.
* `NO_PROXY` supports comma-separated hostnames and domain suffix patterns.
* Exact matching behavior can vary with the hostname and cURL version.

# 🗁 Disable Proxy for a Request

Use `--noproxy` to bypass proxy configuration.

### 🖆 Disable Proxy Completely

```bash
curl --noproxy "*" https://example.com
```

### 🖆 Bypass Proxy for One Host

```bash
curl --noproxy example.com \
  https://example.com
```

### 🖆 Bypass Proxy for Multiple Hosts

```bash
curl --noproxy "localhost,127.0.0.1,example.com" \
  https://example.com
```

### 🖆 Override Proxy Settings

```bash
curl --proxy http://proxy.example.com:8080 \
  --noproxy localhost \
  https://localhost:8443
```

# 🗁 Proxy Configuration Files

A reusable cURL configuration file can store common options.

### 🖆 Create a Configuration File

```bash
mkdir -p ~/.config/curl
nano ~/.config/curl/curlrc
```

Add:

```text
proxy = "http://proxy.example.com:8080"
connect-timeout = 10
max-time = 60
```

### 🖆 Use the Configuration

```bash
curl https://example.com
```

cURL normally reads its default configuration file automatically when available.

### 🖆 Disable the Default Configuration File

Use `-q` as the first cURL option:

```bash
curl -q https://example.com
```

This prevents cURL from loading the default configuration file.

### 🖆 Use a Custom Configuration File

```bash
curl --config ./curlrc https://example.com
```

Configuration files can contain sensitive information. Restrict file permissions when they include credentials.

```bash
chmod 600 ~/.config/curl/curlrc
```

# 🗁 TLS Fundamentals

TLS (Transport Layer Security) protects communication between clients and servers.

HTTPS uses HTTP over TLS to provide:

* Confidentiality through encryption.
* Integrity through cryptographic protection.
* Authentication through certificate validation.

### 🖆 TLS Connection Flow

```mermaid
sequenceDiagram
    participant C as cURL Client
    participant S as HTTPS Server

    C->>S: ClientHello
    S->>C: ServerHello and Certificate
    C->>C: Validate Certificate
    C->>S: Key Exchange and Finished
    S->>C: Finished
    C->>S: Encrypted HTTP Request
    S->>C: Encrypted HTTP Response
```

The exact handshake sequence depends on the TLS version and negotiated cipher suite.

### 🖆 HTTPS Request

```bash
curl https://example.com
```

cURL negotiates a TLS connection before sending the HTTP request.

### 🖆 Inspect TLS Connection Details

```bash
curl -v https://example.com
```

Verbose output can show:

* TLS handshake information.
* Certificate verification results.
* Negotiated TLS version.
* Cipher information.
* HTTP request and response headers.

For more focused output:

```bash
curl -sS -o /dev/null -w \
  "HTTP: %{http_code}\nTLS verification: %{ssl_verify_result}\n" \
  https://example.com
```

The `ssl_verify_result` value is normally `0` when certificate verification succeeds.

# 🗁 TLS Version Configuration

cURL supports options for controlling the minimum and maximum TLS versions.

### 🖆 Require TLS 1.2 or Newer

```bash
curl --tlsv1.2 https://example.com
```

This sets TLS 1.2 as the minimum version in modern cURL behavior.

### 🖆 Require TLS 1.3 or Newer

```bash
curl --tlsv1.3 https://example.com
```

### 🖆 Set Minimum and Maximum TLS Versions

```bash
curl --tlsv1.2 \
  --tls-max 1.2 \
  https://example.com
```

This restricts negotiation to TLS 1.2.

Another example:

```bash
curl --tlsv1.2 \
  --tls-max 1.3 \
  https://example.com
```

This permits TLS 1.2 or TLS 1.3.

### 🖆 Check Supported TLS Versions

```bash
curl -V
```

The output includes the TLS backend and supported protocol information.

TLS capabilities depend on the cURL version and its TLS library.

# 🗁 Certificate Validation

When connecting to an HTTPS server, cURL validates the server certificate.

Validation normally includes:

* Certificate chain verification.
* Certificate validity dates.
* Certificate authority trust.
* Hostname verification.

### 🖆 Normal Certificate Verification

```bash
curl https://example.com
```

Certificate verification is enabled by default.

### 🖆 Display Certificate Verification Errors

```bash
curl -v https://example.com
```

### 🖆 Use a Custom Certificate Authority

Use `--cacert` to specify a CA certificate bundle.

```bash
curl --cacert ./ca-certificate.pem \
  https://internal.example.com
```

This is useful when connecting to internal services that use certificates issued by a private certificate authority.

### 🖆 Use a CA Directory

```bash
curl --capath /etc/ssl/certs \
  https://example.com
```

The directory must be prepared in the format expected by the TLS backend.

### 🖆 Use a Custom CA for a Single Request

```bash
curl --cacert ./company-root-ca.pem \
  https://api.internal.example.com
```

### 🖆 Inspect the System CA Store

On Debian and Ubuntu:

```bash
ls -la /etc/ssl/certs/
```

Check the CA bundle:

```bash
ls -l /etc/ssl/certs/ca-certificates.crt
```

Update the system CA certificates:

```bash
sudo update-ca-certificates
```

# 🗁 Client Certificates and Mutual TLS

Mutual TLS (mTLS) is a TLS authentication method in which both the client and server authenticate each other using certificates.

It is commonly used for:

* Internal APIs.
* Service-to-service communication.
* Enterprise integrations.
* Secure machine-to-machine authentication.

### 🖆 mTLS Connection Flow

```mermaid
sequenceDiagram
    participant C as cURL Client
    participant S as API Server

    C->>S: TLS ClientHello
    S->>C: Server Certificate
    C->>C: Verify Server Certificate
    S->>C: Request Client Certificate
    C->>S: Client Certificate
    S->>S: Validate Client Certificate
    S->>C: TLS Handshake Complete
    C->>S: HTTP Request
    S->>C: HTTP Response
```

### 🖆 Provide a Client Certificate

Use `--cert`.

```bash
curl --cert ./client.crt \
  https://api.example.com
```

### 🖆 Provide a Private Key

Use `--key`.

```bash
curl --cert ./client.crt \
  --key ./client.key \
  https://api.example.com
```

### 🖆 Use a Combined PEM File

If the certificate and private key are stored together:

```bash
curl --cert ./client.pem \
  https://api.example.com
```

### 🖆 Use an Encrypted Private Key

```bash
curl --cert ./client.crt \
  --key ./client.key \
  --pass "your-passphrase" \
  https://api.example.com
```

Avoid exposing passphrases in shell history or process listings. Prefer a protected interactive or secret-management workflow.

### 🖆 Specify Certificate Type

```bash
curl --cert-type PEM \
  --cert ./client.crt \
  --key-type PEM \
  --key ./client.key \
  https://api.example.com
```

The certificate and private key must match and be accepted by the server.

# 🗁 Disable Certificate Verification

The `-k` or `--insecure` option disables certificate verification.

```bash
curl -k https://example.com
```

This can help diagnose certificate-related problems in a controlled test environment.

However, disabling verification removes an important TLS security control. It makes the connection vulnerable to man-in-the-middle attacks.

Prefer fixing the certificate chain or providing the correct CA certificate:

```bash
curl --cacert ./company-ca.pem \
  https://internal.example.com
```

Do not use `-k` as a permanent solution for production API integrations.

# 🗁 TLS Cipher and Cryptographic Configuration

TLS cipher suites determine the cryptographic algorithms used during a TLS connection.

cURL exposes cipher configuration options, but supported values depend on the TLS backend and protocol version.

### 🖆 Configure TLS 1.2 Cipher Suites

Use `--ciphers`.

```bash
curl --tlsv1.2 \
  --ciphers 'ECDHE-RSA-AES128-GCM-SHA256' \
  https://example.com
```

The cipher must be supported by the TLS backend and accepted by the server.

### 🖆 Configure TLS 1.3 Cipher Suites

Use `--tls13-ciphers` when supported by the installed cURL build.

```bash
curl --tlsv1.3 \
  --tls13-ciphers 'TLS_AES_128_GCM_SHA256' \
  https://example.com
```

TLS 1.3 cipher suite names and configuration support differ from TLS 1.2.

### 🖆 Inspect TLS Backend

```bash
curl -V
```

Different builds may use OpenSSL, GnuTLS, Schannel, Secure Transport, or another TLS implementation.

# 🗁 Proxy TLS Configuration

A proxy connection and a destination TLS connection are separate security layers.

For an HTTPS destination accessed through an HTTP proxy, the client normally establishes a tunnel using HTTP CONNECT and then negotiates TLS with the destination server.

An HTTPS proxy adds TLS protection between the client and the proxy itself.

### 🖆 HTTPS Proxy

```bash
curl --proxy https://proxy.example.com:8443 \
  https://api.example.com
```

### 🖆 Validate the HTTPS Proxy Certificate

```bash
curl --proxy https://proxy.example.com:8443 \
  --proxy-cacert ./proxy-ca.pem \
  https://api.example.com
```

### 🖆 Use a Client Certificate for Proxy Authentication

```bash
curl --proxy https://proxy.example.com:8443 \
  --proxy-cert ./proxy-client.crt \
  --proxy-key ./proxy-client.key \
  https://api.example.com
```

### 🖆 Use Separate Proxy and Destination CAs

```bash
curl \
  --proxy https://proxy.example.com:8443 \
  --proxy-cacert ./proxy-ca.pem \
  --cacert ./destination-ca.pem \
  https://api.internal.example.com
```

The proxy-specific certificate options validate the proxy connection. The regular certificate options validate the destination server connection.

### 🖆 Proxy and Destination Certificate Options

| Option | Purpose |
|---|---|
| `--proxy-cacert` | CA certificate for HTTPS proxy |
| `--proxy-capath` | CA directory for HTTPS proxy |
| `--proxy-cert` | Client certificate for proxy |
| `--proxy-key` | Private key for proxy client certificate |
| `--proxy-insecure` | Disable HTTPS proxy certificate verification |
| `--cacert` | CA certificate for destination server |
| `--capath` | CA directory for destination server |
| `--cert` | Client certificate for destination server |
| `--key` | Private key for destination server |
| `--insecure` | Disable destination certificate verification |

# 🗁 TLS Troubleshooting

### 🖆 Certificate Verification Failed

Example:

```text
curl: (60) SSL certificate problem: unable to get local issuer certificate
```

Possible causes:

* Missing intermediate certificate.
* Private CA not trusted.
* Outdated system CA bundle.
* Incorrect certificate chain.
* Incorrect server configuration.

Inspect the connection:

```bash
curl -v https://example.com
```

Try the correct CA bundle:

```bash
curl --cacert ./root-ca.pem \
  https://example.com
```

### 🖆 Certificate Has Expired

Example:

```text
curl: (60) SSL certificate problem: certificate has expired
```

Check the system clock:

```bash
date
```

Inspect a local certificate:

```bash
openssl x509 -in server.crt -noout -dates
```

The server administrator may need to renew the certificate.

### 🖆 Hostname Mismatch

Example:

```text
curl: (60) SSL: no alternative certificate subject name matches target hostname
```

The certificate does not identify the hostname being requested.

Check that:

* The URL uses the correct hostname.
* The certificate includes the hostname in its Subject Alternative Name (SAN).
* The server presents the correct certificate.

### 🖆 TLS Handshake Failure

Example:

```text
curl: (35) OpenSSL SSL_connect: SSL_ERROR_SYSCALL
```

Possible causes:

* Incompatible TLS versions.
* Unsupported cipher suites.
* Server-side TLS configuration problems.
* Proxy interference.
* Network interruptions.

Inspect verbose output:

```bash
curl -v https://example.com
```

Test a supported TLS version:

```bash
curl --tlsv1.2 https://example.com
```

### 🖆 Proxy Connection Failure

Example:

```text
curl: (5) Could not resolve proxy
```

Check proxy hostname resolution:

```bash
getent hosts proxy.example.com
```

Check connectivity to the proxy:

```bash
nc -vz proxy.example.com 8080
```

Inspect proxy environment variables:

```bash
env | grep -i proxy
```

### 🖆 Proxy Authentication Failure

Example:

```text
curl: (97) proxy authentication required
```

Check:

* Proxy username and password.
* Required authentication method.
* Whether the account is permitted to use the proxy.
* Whether the proxy requires domain-based credentials.

Example:

```bash
curl --proxy http://proxy.example.com:8080 \
  --proxy-anyauth \
  --proxy-user username \
  https://example.com
```

# 🗁 Useful Proxy and TLS Options

| Option | Description |
|---|---|
| `-x` | Set proxy |
| `--proxy` | Set proxy |
| `-U` | Set proxy username and password |
| `--proxy-user` | Configure proxy authentication |
| `--proxy-basic` | Use Basic proxy authentication |
| `--proxy-anyauth` | Let cURL negotiate proxy authentication |
| `--proxy-insecure` | Skip HTTPS proxy certificate verification |
| `--proxy-cacert` | Specify HTTPS proxy CA certificate |
| `--noproxy` | Bypass proxy for specified hosts |
| `--cacert` | Specify destination CA certificate |
| `--capath` | Specify destination CA directory |
| `--cert` | Specify client certificate |
| `--key` | Specify client private key |
| `--pass` | Specify certificate or key passphrase |
| `--cert-type` | Specify client certificate format |
| `--key-type` | Specify private key format |
| `--insecure` | Disable destination certificate verification |
| `--tlsv1.2` | Require TLS 1.2 or newer |
| `--tlsv1.3` | Require TLS 1.3 or newer |
| `--tls-max` | Set maximum TLS version |
| `--ciphers` | Configure TLS 1.2 and earlier cipher suites |
| `--tls13-ciphers` | Configure TLS 1.3 cipher suites |
| `-v` | Enable verbose output |
| `-V` | Display cURL version and build information |

# 🗁 Practical Examples

### 🖆 Access an API Through a Corporate Proxy

```bash
curl \
  --proxy http://proxy.company.local:8080 \
  --connect-timeout 10 \
  --max-time 60 \
  https://api.example.com/health
```

### 🖆 Access an Internal API with a Private CA

```bash
curl \
  --cacert ./company-root-ca.pem \
  https://api.internal.example.com/health
```

### 🖆 Access an API Using Mutual TLS

```bash
curl \
  --cert ./client.crt \
  --key ./client.key \
  --cacert ./server-ca.pem \
  https://api.example.com/secure
```

### 🖆 Use a SOCKS5 Proxy with Remote DNS

```bash
curl \
  --proxy socks5h://127.0.0.1:1080 \
  https://example.com
```

### 🖆 Inspect an HTTPS Connection

```bash
curl \
  --verbose \
  --output /dev/null \
  https://example.com
```

### 🖆 Test a Specific TLS Version

```bash
curl \
  --tlsv1.3 \
  --verbose \
  https://example.com
```

### 🖆 Check Certificate Verification Status

```bash
curl \
  --silent \
  --show-error \
  --output /dev/null \
  --write-out "HTTP: %{http_code}\nTLS verification: %{ssl_verify_result}\n" \
  https://example.com
```

### 🖆 Use a Proxy Except for Internal Services

```bash
export HTTPS_PROXY="http://proxy.company.local:8080"
export NO_PROXY="localhost,127.0.0.1,.internal.example.com"

curl https://api.example.com
curl https://service.internal.example.com
```

# 🗁 Security Best Practices

* Keep TLS certificate verification enabled.
* Use TLS 1.2 or newer; prefer TLS 1.3 when supported.
* Use trusted CA certificates.
* Never expose private keys in public repositories.
* Protect certificate and key files with restrictive permissions.
* Avoid placing proxy passwords directly in shell commands.
* Use a secure secret-management mechanism for automation.
* Validate both proxy and destination certificates when using HTTPS proxies.
* Use mTLS when client certificate authentication is required.
* Avoid permanently disabling TLS verification.
* Keep cURL and its TLS backend updated.
* Avoid logging sensitive authorization headers or credentials.
* Use `NO_PROXY` carefully to prevent unintended direct connections.

Restrict private key permissions:

```bash
chmod 600 client.key
```

Check the installed cURL version:

```bash
curl --version
```

# 🗁 Exercises

### 🖆 Beginner

* Send an HTTPS request through an HTTP proxy.
* Configure a SOCKS5 proxy.
* Set and unset proxy environment variables.
* Bypass the proxy for localhost.
* Inspect a TLS connection using verbose output.

### 🖆 Intermediate

* Configure proxy authentication.
* Use a private CA certificate.
* Restrict a connection to TLS 1.2.
* Diagnose an expired certificate.
* Configure different proxy and destination CA certificates.

### 🖆 Advanced

* Configure mutual TLS authentication.
* Access an internal API through a corporate HTTPS proxy.
* Create a reusable cURL configuration file.
* Troubleshoot a proxy authentication failure.
* Compare TLS negotiation behavior between TLS 1.2 and TLS 1.3.

# 🗁 Knowledge Check

* What is the difference between an HTTP proxy and a SOCKS5 proxy?
* What is the purpose of the HTTP CONNECT method?
* What is the difference between `socks5://` and `socks5h://`?
* Why does cURL reject an untrusted certificate?
* What does `--cacert` configure?
* What is mutual TLS?
* What is the difference between `--insecure` and `--proxy-insecure`?
* How can you bypass a proxy for an internal hostname?
* Why should private keys have restrictive file permissions?
* How can you inspect the TLS version negotiated by a connection?

# 🗁 References

* [cURL Proxy Documentation](https://curl.se/docs/manpage.html#-x)
* [cURL TLS Certificate Verification](https://curl.se/docs/sslcerts.html)
* [cURL TLS Options](https://curl.se/docs/manpage.html#--tlsv1.2)
* [cURL Environment Variables](https://curl.se/docs/manpage.html#ENVIRONMENT)
* [cURL FAQ](https://curl.se/docs/faq.html)
* [OpenSSL Documentation](https://docs.openssl.org/)
* [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
