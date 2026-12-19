# Proxy Problem

A proxy problem occurs when a client, application, or server cannot communicate correctly through a proxy server. A proxy acts as an intermediary between a client and another network service, forwarding requests and returning responses.

Proxies are commonly used for internet access control, content filtering, caching, privacy, traffic inspection, reverse proxying, and application delivery.

Incorrect proxy settings, unavailable proxy servers, authentication failures, DNS resolution issues, certificate problems, and access-control policies can interrupt network communication.

This guide explains how to identify, diagnose, and resolve common proxy-related problems on Linux, Windows, browsers, and web servers.

# 🗁 Common Symptoms

* Websites do not load when a proxy is enabled.
* Applications display proxy connection errors.
* Browser requests fail with HTTP `407 Proxy Authentication Required`.
* Some websites work while others are inaccessible.
* Internet access works when the proxy is disabled but fails when enabled.
* Applications cannot connect because they use incorrect proxy environment variables.
* Internal services are inaccessible through a corporate proxy.
* HTTPS websites display certificate or TLS errors.
* A reverse-proxied application returns HTTP `502 Bad Gateway`.
* A reverse proxy returns HTTP `504 Gateway Timeout`.
* Proxy authentication repeatedly fails.
* Proxy connections are slow or unstable.
* DNS resolution behaves differently when using a proxy.
* Applications bypass the configured proxy unexpectedly.

# 🗁 Understanding Proxy Types

Different proxy types handle traffic differently.

| Proxy Type | Description | Common Use |
|---|---|---|
| Forward proxy | Acts on behalf of clients accessing external services | Corporate internet access |
| Reverse proxy | Receives requests on behalf of backend servers | Web application delivery |
| Transparent proxy | Intercepts traffic without requiring explicit client proxy configuration | Network filtering and monitoring |
| HTTP proxy | Handles HTTP requests and may support HTTPS tunneling | Web browsing |
| SOCKS proxy | Relays network traffic through a SOCKS protocol | General application traffic |
| Caching proxy | Stores reusable responses to reduce upstream requests | Bandwidth optimization |

# 🗁 How a Forward Proxy Works

A forward proxy receives requests from internal clients and forwards them to external destinations.

```mermaid
flowchart TD
    A["Client Application"] --> B["Forward Proxy"]
    B --> C["Authentication and Policy Check"]
    C --> D{"Request Allowed?"}
    D -->|Yes| E["External Web Server"]
    D -->|No| F["Access Denied"]
    E --> G["Response"]
    G --> B
    B --> A
```

# 🗁 How a Reverse Proxy Works

A reverse proxy receives client requests and forwards them to backend application servers.

```mermaid
flowchart TD
    A["Browser or Client"] --> B["Reverse Proxy"]
    B --> C["Routing and Load Balancing"]
    C --> D["Backend Application"]
    D --> E["Application Response"]
    E --> B
    B --> A
```

# 🗁 Common Causes

| Cause | Description |
|---|---|
| Incorrect proxy address | Client uses the wrong hostname or IP address |
| Incorrect proxy port | Proxy service listens on a different port |
| Proxy service unavailable | Proxy server is stopped or unreachable |
| Authentication failure | Credentials are missing, expired, or incorrect |
| DNS resolution failure | Client cannot resolve the proxy hostname |
| Firewall blocking | Proxy traffic is blocked by a host or network firewall |
| Incorrect environment variables | Applications use invalid proxy variables |
| Browser configuration mismatch | Browser uses a different proxy configuration |
| PAC file problem | Proxy Auto-Configuration script is unavailable or incorrect |
| Certificate issue | HTTPS interception or TLS certificate validation fails |
| Unsupported protocol | Application does not support the configured proxy type |
| Access-control policy | Proxy blocks the requested destination or category |
| Backend failure | Reverse proxy cannot reach the application server |
| Incorrect upstream configuration | Reverse proxy forwards requests to the wrong backend |
| Proxy timeout | Proxy or backend does not respond within the configured timeout |

# 🗁 Troubleshooting Workflow

Follow a structured process to identify whether the problem originates from the client, proxy, network, or destination service.

```mermaid
flowchart TD
    A["Identify affected application"] --> B["Check proxy configuration"]
    B --> C["Verify proxy hostname and port"]
    C --> D["Test proxy server connectivity"]
    D --> E["Check proxy authentication"]
    E --> F["Inspect proxy logs"]
    F --> G["Check DNS, firewall and TLS"]
    G --> H["Test destination through proxy"]
    H --> I["Inspect reverse proxy and backend if applicable"]
    I --> J["Apply targeted correction"]
    J --> K["Retest application"]
    K --> L["Document and monitor"]
```

# 🗁 Step 1: Identify the Proxy Configuration

First determine whether the affected application uses a proxy.

Collect:

* Proxy hostname or IP address.
* Proxy port.
* Proxy protocol.
* Authentication requirements.
* Proxy configuration method.
* Affected application.
* Destination hostname or IP address.
* Time of failure.
* Whether direct connectivity works.

Example:

```text
Proxy Type:       HTTP Proxy
Proxy Host:       proxy.example.local
Proxy Port:       8080
Authentication:   Required
Affected Client:  192.168.10.25
Destination:      example.com
```

Check whether the proxy is configured manually, through automatic discovery, through a PAC file, or through centralized device policy.

# 🗁 Step 2: Verify Proxy Server Availability

Confirm that the proxy server is running and reachable.

Check hostname resolution:

```bash
getent hosts proxy.example.local
```

Check basic connectivity:

```bash
ping -c 4 proxy.example.local
```

Ping may be blocked, so a failed ping does not prove that the proxy service is unavailable.

Test the proxy TCP port:

```bash
nc -vz proxy.example.local 8080
```

On Windows:

```powershell
Test-NetConnection proxy.example.local -Port 8080
```

A successful TCP connection confirms that the port is reachable, but it does not prove that the proxy accepts requests or that authentication succeeds.

If the connection fails, investigate:

* Proxy server status.
* Hostname resolution.
* Network routing.
* Firewall rules.
* Listening port.
* Network interface configuration.

# 🗁 Step 3: Check Whether the Proxy Service Is Running

On a Linux proxy server, inspect listening ports:

```bash
sudo ss -lntp
```

Check a specific port:

```bash
sudo ss -lntp | grep ':8080'
```

Check the proxy service status. For Squid:

```bash
sudo systemctl status squid
```

Check recent logs:

```bash
sudo journalctl -u squid -n 100
```

Restart the service only after identifying and correcting the underlying issue:

```bash
sudo systemctl restart squid
```

For other proxy products, use their corresponding service names and management commands.

# 🗁 Step 4: Inspect Client Proxy Settings on Linux

Linux applications may obtain proxy settings from environment variables, desktop settings, application-specific configuration, or system network configuration.

Display proxy-related environment variables:

```bash
env | grep -i proxy
```

Common variables include:

```bash
HTTP_PROXY
HTTPS_PROXY
ALL_PROXY
NO_PROXY
```

Example configuration:

```bash
export HTTP_PROXY="http://proxy.example.local:8080"
export HTTPS_PROXY="http://proxy.example.local:8080"
export NO_PROXY="localhost,127.0.0.1,.internal.example"
```

Some applications recognize lowercase variable names instead:

```bash
export http_proxy="http://proxy.example.local:8080"
export https_proxy="http://proxy.example.local:8080"
export no_proxy="localhost,127.0.0.1,.internal.example"
```

Check both uppercase and lowercase variants because application behavior differs.

Remove an incorrect variable from the current shell:

```bash
unset HTTP_PROXY
unset HTTPS_PROXY
unset ALL_PROXY
unset http_proxy
unset https_proxy
unset all_proxy
```

The `NO_PROXY` variable specifies destinations that should bypass the proxy. Incorrect entries can cause internal applications to use an unintended connection path.

For persistent settings, inspect relevant shell startup files, desktop network settings, or application configuration.

# 🗁 Step 5: Inspect Proxy Settings on Windows

Windows supports several proxy configuration mechanisms.

Open the graphical settings:

```text
Settings
  -> Network & internet
  -> Proxy
```

Inspect:

* Automatically detect settings.
* Use setup script.
* Use a proxy server.
* Proxy address and port.
* Exceptions for local addresses.

Display WinHTTP proxy configuration:

```powershell
netsh winhttp show proxy
```

Reset WinHTTP proxy configuration to direct access:

```powershell
netsh winhttp reset proxy
```

This changes WinHTTP configuration and does not necessarily remove proxy settings configured separately in Windows user settings or individual browsers.

Import proxy settings from the current user's Internet Options configuration:

```powershell
netsh winhttp import proxy source=ie
```

Use this only when the WinHTTP configuration is intended to match the applicable user proxy settings.

# 🗁 Step 6: Check Browser Proxy Settings

Browsers may use operating-system proxy settings, browser-specific configuration, extensions, or enterprise policies.

Check:

* Manual proxy address and port.
* Automatic proxy detection.
* PAC script URL.
* Proxy authentication.
* Browser extensions.
* Managed browser policies.
* Local proxy bypass rules.

For Chromium-based browsers, inspect:

```text
chrome://settings/system
```

For Firefox:

```text
Settings
  -> General
  -> Network Settings
  -> Settings
```

Firefox may use:

* No proxy.
* Auto-detect proxy settings.
* System proxy settings.
* Manual proxy configuration.
* Automatic proxy configuration URL.

If one browser works while another fails, compare their proxy configuration and certificate trust settings.

# 🗁 Step 7: Test Requests Through the Proxy

Use `curl` to test whether an HTTP or HTTPS request succeeds through the configured proxy.

HTTP request:

```bash
curl -x http://proxy.example.local:8080 \
     http://example.com
```

HTTPS request through an HTTP proxy:

```bash
curl -x http://proxy.example.local:8080 \
     https://example.com
```

Specify a proxy explicitly:

```bash
curl --proxy http://192.168.10.10:8080 \
     https://example.com
```

Test without using environment proxy variables:

```bash
curl --noproxy '*' https://example.com
```

This direct test is useful for comparing proxy-based and direct connectivity, provided direct access is permitted by the network policy.

Inspect detailed connection behavior:

```bash
curl -v -x http://proxy.example.local:8080 \
     https://example.com
```

Look for:

* Proxy DNS resolution.
* TCP connection establishment.
* HTTP CONNECT tunnel response.
* Proxy authentication challenges.
* TLS handshake results.
* Destination HTTP response.

A successful proxy tunnel does not guarantee that the destination application itself is functioning correctly.

# 🗁 Step 8: Understand Common HTTP Proxy Errors

Proxy-related HTTP status codes help identify the failure category.

| Status Code | Meaning | Possible Cause |
|---|---|---|
| 400 | Bad Request | Invalid or malformed request |
| 403 | Forbidden | Proxy policy denies access |
| 407 | Proxy Authentication Required | Credentials are missing or invalid |
| 502 | Bad Gateway | Proxy received an invalid or failed upstream response |
| 503 | Service Unavailable | Proxy or upstream service is unavailable |
| 504 | Gateway Timeout | Proxy did not receive an upstream response in time |

The meaning of an error depends on whether it was generated by a forward proxy, reverse proxy, gateway, or application server.

# 🗁 Step 9: Troubleshoot Proxy Authentication

Some corporate proxies require user or service authentication.

Common authentication methods include:

* Basic authentication.
* Digest authentication.
* NTLM.
* Kerberos.
* Integrated Windows Authentication.
* Proxy-specific authentication mechanisms.

A typical error is:

```text
HTTP/1.1 407 Proxy Authentication Required
```

Test authentication with `curl`:

```bash
curl -x http://proxy.example.local:8080 \
     --proxy-user username \
     https://example.com
```

Curl prompts for the password when it is not included in the command.

Avoid placing passwords directly in shell commands because they may be exposed through shell history, process inspection, or logs.

Investigate:

* Expired passwords.
* Incorrect usernames.
* Domain qualification requirements.
* Unsupported authentication methods.
* Kerberos ticket availability.
* Proxy account restrictions.
* Time synchronization problems affecting authentication.

For Windows integrated authentication, verify that the client is correctly joined to the intended domain and that the proxy supports the configured authentication mechanism.

# 🗁 Step 10: Check Proxy Auto-Configuration (PAC)

A PAC file contains JavaScript logic that determines which proxy should be used for a destination.

A browser may retrieve the PAC file from a URL such as:

```text
http://proxy.example.local/proxy.pac
```

Check whether the PAC file is accessible:

```bash
curl -I http://proxy.example.local/proxy.pac
```

Download and inspect it:

```bash
curl -o proxy.pac http://proxy.example.local/proxy.pac
```

A PAC file commonly defines a function similar to:

```javascript
function FindProxyForURL(url, host) {
    if (isPlainHostName(host) ||
        dnsDomainIs(host, ".internal.example")) {
        return "DIRECT";
    }

    return "PROXY proxy.example.local:8080";
}
```

Investigate:

* Incorrect PAC URL.
* Unavailable PAC hosting server.
* JavaScript syntax errors.
* Incorrect hostname matching.
* DNS-dependent PAC conditions.
* Invalid proxy addresses.
* Incorrect direct-access exceptions.

PAC behavior can vary by client implementation. Test the actual browser or application that experiences the issue.

# 🗁 Step 11: Check DNS Resolution

Proxy-related DNS failures can occur at either the client or proxy server.

With a conventional HTTP proxy, the client generally resolves the proxy hostname, while the proxy may resolve the destination hostname.

For HTTPS through an HTTP proxy, the client normally sends a CONNECT request containing the destination hostname, and the proxy typically resolves that hostname.

For SOCKS proxies, DNS behavior depends on whether the client performs local resolution or requests remote resolution through the proxy.

Check proxy hostname resolution:

```bash
getent hosts proxy.example.local
```

Check destination resolution from the client:

```bash
getent hosts example.com
```

Test a request through the proxy:

```bash
curl -v -x http://proxy.example.local:8080 \
     https://example.com
```

If the proxy resolves destination names, inspect DNS configuration and resolver logs on the proxy server as well.

# 🗁 Step 12: Check Firewall Rules

A firewall may block:

* Client-to-proxy traffic.
* Proxy-to-destination traffic.
* DNS requests from the proxy.
* Authentication services.
* HTTPS CONNECT traffic.
* Reverse proxy connections to backend servers.

Identify the actual traffic path before modifying firewall rules.

On Linux:

```bash
sudo nft list ruleset
```

For iptables-based systems:

```bash
sudo iptables -L -n -v
```

Check whether the proxy port is allowed:

```bash
sudo ufw status verbose
```

For Windows:

```powershell
Get-NetFirewallProfile
Get-NetFirewallRule -Enabled True
```

Inspect network firewall logs and counters where available.

Permit only the required source networks, destination addresses, protocols, and ports.

# 🗁 Step 13: Investigate HTTPS Proxy and Certificate Problems

HTTPS traffic through an HTTP proxy commonly uses the CONNECT method to establish a tunnel.

The client then performs a TLS handshake with the destination through that tunnel.

Some corporate proxies inspect HTTPS traffic by terminating and re-establishing TLS connections. In this design, clients may need to trust an organization-managed certificate authority.

Common errors include:

* Certificate authority not trusted.
* Certificate hostname mismatch.
* Expired certificate.
* Incorrect system date or time.
* TLS protocol incompatibility.
* TLS inspection policy failure.
* Missing corporate root certificate.

Inspect the certificate chain:

```bash
openssl s_client \
    -connect example.com:443 \
    -servername example.com \
    -showcerts
```

For proxy-based HTTPS testing:

```bash
curl -v \
     -x http://proxy.example.local:8080 \
     https://example.com
```

Check the system trust store and the certificate authority deployed by the organization.

Do not permanently disable TLS certificate verification to work around a proxy certificate problem.

# 🗁 Step 14: Troubleshoot SOCKS Proxy Problems

SOCKS proxies operate differently from HTTP proxies and support a broader range of application traffic.

Common SOCKS versions are:

* SOCKS4.
* SOCKS4a.
* SOCKS5.

Test a SOCKS5 proxy:

```bash
curl --socks5 proxy.example.local:1080 \
     https://example.com
```

Use proxy-side DNS resolution with SOCKS5:

```bash
curl --socks5-hostname proxy.example.local:1080 \
     https://example.com
```

The distinction matters:

* `--socks5` resolves the destination hostname locally.
* `--socks5-hostname` requests hostname resolution through the SOCKS proxy.

For applications that use SOCKS, verify:

* Correct SOCKS version.
* Correct proxy address and port.
* Authentication requirements.
* DNS resolution behavior.
* Application compatibility.
* Firewall access to the SOCKS service.

# 🗁 Step 15: Troubleshoot Reverse Proxy Problems

Reverse proxies can fail even when the frontend proxy service is running.

Common reverse proxy symptoms include:

| Error | Possible Cause |
|---|---|
| 502 Bad Gateway | Backend unavailable or invalid upstream response |
| 503 Service Unavailable | No healthy backend or service unavailable |
| 504 Gateway Timeout | Backend response exceeds configured timeout |
| 400 Bad Request | Invalid request or incorrect forwarded headers |
| 413 Payload Too Large | Request body exceeds configured limit |

First verify that the reverse proxy is running:

```bash
sudo systemctl status nginx
```

Check its configuration:

```bash
sudo nginx -t
```

Inspect recent service logs:

```bash
sudo journalctl -u nginx -n 100
```

Inspect Nginx error logs:

```bash
sudo tail -n 100 /var/log/nginx/error.log
```

Check the backend service:

```bash
curl -v http://127.0.0.1:3000
```

If the backend runs on another server:

```bash
curl -v http://192.168.20.50:3000
```

Verify:

* Upstream IP address and port.
* Backend service status.
* Network routing.
* Firewall rules.
* DNS resolution.
* Backend response time.
* TLS configuration.
* Request headers.
* Load-balancer health checks.

# 🗁 Step 16: Inspect Nginx Reverse Proxy Configuration

Example Nginx reverse proxy configuration:

```nginx
server {
    listen 80;
    server_name app.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Validate the configuration:

```bash
sudo nginx -t
```

Reload Nginx after successful validation:

```bash
sudo systemctl reload nginx
```

Check the backend directly:

```bash
curl -I http://127.0.0.1:3000
```

If the backend is unreachable, resolve the backend service or network issue before changing proxy timeout values.

# 🗁 Step 17: Check Proxy Logs

Proxy logs provide information about requests, authentication, policy decisions, upstream failures, and timeouts.

### 🖆 Squid Access Logs

A common Squid access log location is:

```text
/var/log/squid/access.log
```

Inspect recent requests:

```bash
sudo tail -f /var/log/squid/access.log
```

Inspect errors:

```bash
sudo tail -f /var/log/squid/cache.log
```

Search for a destination:

```bash
sudo grep 'example.com' /var/log/squid/access.log
```

Common Squid log results include:

| Result | General Meaning |
|---|---|
| `TCP_TUNNEL/200` | Successful tunnel establishment |
| `TCP_DENIED/403` | Request denied by access policy |
| `TCP_DENIED/407` | Proxy authentication required |
| `TCP_MISS/200` | Successful request not served from cache |
| `TCP_HIT/200` | Response served from cache |
| `TCP_MISS/503` | Request failed with service-unavailable status |

Exact log results depend on Squid version, configuration, and request type.

### 🖆 Nginx Logs

Access log:

```bash
sudo tail -f /var/log/nginx/access.log
```

Error log:

```bash
sudo tail -f /var/log/nginx/error.log
```

Correlate timestamps, client addresses, upstream addresses, and HTTP status codes.

# 🗁 Step 18: Check Proxy Environment Variables in Applications

Command-line tools, package managers, programming runtimes, and services may use their own proxy configuration.

For example, Python applications may read environment variables:

```python
import os

print(os.environ.get("HTTP_PROXY"))
print(os.environ.get("HTTPS_PROXY"))
print(os.environ.get("NO_PROXY"))
```

A Python HTTP request using the environment configuration:

```python
import requests

response = requests.get(
    "https://example.com",
    timeout=10
)

print(response.status_code)
```

To configure a proxy explicitly:

```python
import requests

proxies = {
    "http": "http://proxy.example.local:8080",
    "https": "http://proxy.example.local:8080",
}

response = requests.get(
    "https://example.com",
    proxies=proxies,
    timeout=10
)

print(response.status_code)
```

Check application-specific settings when the browser works but a command-line tool, service, or application fails.

Also inspect service-manager environment configuration. A systemd service may not inherit the proxy variables from an interactive terminal.

# 🗁 Step 19: Investigate Proxy Performance Problems

Slow proxy access may result from:

* High proxy CPU or memory usage.
* Insufficient network bandwidth.
* DNS lookup delays.
* Slow upstream servers.
* Excessive TLS inspection overhead.
* Cache storage problems.
* Connection limits.
* High concurrent request volume.
* Incorrect timeout settings.
* Packet loss between client, proxy, and destination.

Check Linux resource usage:

```bash
top
```

Check memory:

```bash
free -h
```

Check network interfaces:

```bash
ip -s link
```

Check active connections:

```bash
ss -s
```

Measure request duration:

```bash
curl -o /dev/null -s \
     -w 'DNS: %{time_namelookup}s\nConnect: %{time_connect}s\nTLS: %{time_appconnect}s\nTotal: %{time_total}s\n' \
     -x http://proxy.example.local:8080 \
     https://example.com
```

Compare direct and proxied requests where direct access is permitted.

# 🗁 Step 20: Verify the Fix

After correcting the proxy configuration:

1. Confirm the proxy service is running.
2. Verify the proxy hostname resolves correctly.
3. Confirm the configured port is reachable.
4. Check authentication and access policies.
5. Test a request through the proxy.
6. Confirm DNS resolution works at the appropriate endpoint.
7. Verify TLS certificate validation.
8. Check application-specific proxy configuration.
9. Test internal and external destinations as applicable.
10. Confirm reverse proxy backends respond correctly.
11. Review logs for repeated failures.
12. Verify that security policies remain enforced.

# 🗁 Example: Fixing an Incorrect Linux Proxy Configuration

Assume a workstation uses an outdated proxy address.

Incorrect configuration:

```bash
HTTP_PROXY="http://192.168.10.10:8080"
HTTPS_PROXY="http://192.168.10.10:8080"
```

The correct proxy is:

```text
192.168.10.20:8080
```

Update the current shell:

```bash
export HTTP_PROXY="http://192.168.10.20:8080"
export HTTPS_PROXY="http://192.168.10.20:8080"
```

Test connectivity:

```bash
nc -vz 192.168.10.20 8080
```

Test an HTTPS request:

```bash
curl -v -x http://192.168.10.20:8080 \
     https://example.com
```

If the test succeeds, update the persistent configuration source used by the affected application or user session.

# 🗁 Example: Fixing a Reverse Proxy 502 Error

Assume Nginx forwards requests to a Node.js application.

Nginx upstream:

```nginx
proxy_pass http://127.0.0.1:3000;
```

The application is expected to listen on port `3000`, but it has stopped.

Check the listener:

```bash
sudo ss -lntp | grep ':3000'
```

Check the application service:

```bash
sudo systemctl status node-app
```

Inspect logs:

```bash
sudo journalctl -u node-app -n 100
```

Restart the application after identifying and correcting the underlying issue:

```bash
sudo systemctl restart node-app
```

Test the backend directly:

```bash
curl -I http://127.0.0.1:3000
```

Then test the public application through Nginx:

```bash
curl -I http://app.example.com
```

The correct fix is to restore backend availability, not automatically increase the reverse proxy timeout.

# 🗁 Common Mistakes to Avoid

* Disabling the proxy without understanding organizational requirements.
* Assuming every application uses system-wide proxy settings.
* Confusing an HTTP proxy with a SOCKS proxy.
* Using the wrong proxy port.
* Ignoring `NO_PROXY` configuration.
* Placing credentials directly in shell commands.
* Disabling TLS certificate verification permanently.
* Treating every HTTP 502 or 504 response as a proxy configuration problem.
* Changing reverse proxy timeouts before checking backend health.
* Ignoring proxy authentication and access-control logs.
* Assuming successful TCP connectivity proves that proxy requests work.
* Modifying proxy configuration without validating it.
* Restarting production proxy services unnecessarily.
* Leaving temporary diagnostic settings in place.

# 🗁 Prevention and Best Practices

* Maintain documented proxy addresses and ports.
* Use centralized configuration management where appropriate.
* Monitor proxy availability and response time.
* Monitor CPU, memory, disk, and connection utilization.
* Maintain reliable DNS resolution.
* Use secure authentication mechanisms.
* Protect proxy credentials and configuration files.
* Maintain valid TLS certificates and trusted certificate authorities.
* Keep proxy software and operating systems updated.
* Review access-control and bypass policies regularly.
* Maintain appropriate `NO_PROXY` exceptions.
* Monitor reverse proxy backend health.
* Back up proxy configuration before changes.
* Validate configuration syntax before reloading services.
* Maintain useful access and error logs.
* Restrict proxy administration to authorized users.
* Document upstream services and dependencies.
* Test failover and recovery procedures.

# 🗁 Troubleshooting Checklist

* [ ] Identify the affected application and destination.
* [ ] Confirm whether a proxy is required.
* [ ] Verify proxy type, hostname, and port.
* [ ] Check proxy hostname resolution.
* [ ] Test TCP connectivity to the proxy.
* [ ] Confirm the proxy service is running.
* [ ] Inspect Linux or Windows proxy settings.
* [ ] Check browser and application-specific configuration.
* [ ] Verify proxy authentication.
* [ ] Inspect PAC file availability and logic.
* [ ] Check `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY`.
* [ ] Test requests through the proxy.
* [ ] Check DNS resolution at the client and proxy.
* [ ] Inspect firewall rules and network policies.
* [ ] Verify HTTPS tunneling and certificate trust.
* [ ] Check SOCKS proxy settings where applicable.
* [ ] Inspect reverse proxy upstream configuration.
* [ ] Review proxy access and error logs.
* [ ] Check backend service availability.
* [ ] Apply the minimum required correction.
* [ ] Retest application connectivity.
* [ ] Document the root cause and corrective action.

# 🗁 Summary

Proxy problems can originate from incorrect client settings, unavailable proxy services, authentication failures, DNS issues, firewall restrictions, TLS inspection, application-specific configuration, or reverse proxy backend failures.

Effective troubleshooting requires identifying the proxy type and traffic path, testing connectivity at each layer, inspecting logs, and verifying the actual application request.

Apply targeted configuration changes, preserve security controls, and confirm that both proxy connectivity and destination services work correctly.
