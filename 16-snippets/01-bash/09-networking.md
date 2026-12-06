# Bash Networking

Bash provides several utilities for inspecting network connectivity, resolving domain names, transferring data, checking ports, and troubleshooting network-related problems.

This document covers practical networking commands and Bash techniques commonly used in Linux system administration and automation.

# 🗁 Network Interface Information

Use `ip` to inspect network interfaces and IP addresses.

**Display all network interfaces:**

```bash
ip addr
```

**Display a concise interface summary:**

```bash
ip -brief addr
```

**Display active network interfaces:**

```bash
ip link show up
```

**Display routing information:**

```bash
ip route
```

**Display the default gateway:**

```bash
ip route show default
```

**Get the IP address assigned to a specific interface:**

```bash
ip addr show eth0
```

Replace `eth0` with the actual interface name on your system.

# 🗁 Check Network Connectivity

The `ping` command checks whether a remote host is reachable through the network.

**Ping a domain:**

```bash
ping google.com
```

**Send a limited number of packets:**

```bash
ping -c 4 google.com
```

**Ping an IP address:**

```bash
ping -c 4 8.8.8.8
```

**Set an interval between packets:**

```bash
ping -i 2 -c 5 google.com
```

**Use a timeout:**

```bash
ping -W 3 -c 4 google.com
```

Check the exit status:

```bash
if ping -c 1 -W 3 8.8.8.8 >/dev/null 2>&1; then
    echo "Network is reachable"
else
    echo "Network is unreachable"
fi
```

A successful ping does not guarantee that every network service is available. Some hosts and networks block ICMP traffic.

# 🗁 DNS Lookup

DNS translates domain names into IP addresses.

**Resolve a domain using `getent`:**

```bash
getent hosts google.com
```

**Use `nslookup`:**

```bash
nslookup google.com
```

**Use `dig`:**

```bash
dig google.com
```

**Display only the resolved IP addresses:**

```bash
dig +short google.com
```

**Query a specific DNS server:**

```bash
dig @8.8.8.8 google.com
```

**Retrieve mail exchange records:**

```bash
dig MX example.com
```

**Retrieve name server records:**

```bash
dig NS example.com
```

**Retrieve IPv4 records:**

```bash
dig A example.com
```

**Retrieve IPv6 records:**

```bash
dig AAAA example.com
```

# 🗁 Hostname Information

Use `hostname` to inspect or retrieve the system hostname.

**Display the hostname:**

```bash
hostname
```

**Display the fully qualified domain name when configured:**

```bash
hostname -f
```

**Display the system's IP addresses:**

```bash
hostname -I
```

**Resolve a hostname:**

```bash
getent hosts example.com
```

# 🗁 HTTP Requests with cURL

`curl` transfers data using supported network protocols, including HTTP and HTTPS.

**Send a GET request:**

```bash
curl https://example.com
```

**Display response headers:**

```bash
curl -I https://example.com
```

**Display headers and response body:**

```bash
curl -i https://example.com
```

**Follow HTTP redirects:**

```bash
curl -L https://example.com
```

**Download a file using its original filename:**

```bash
curl -O https://example.com/file.zip
```

**Download a file with a custom filename:**

```bash
curl -o archive.zip https://example.com/file.zip
```

**Set a request timeout:**

```bash
curl --max-time 10 https://example.com
```

**Send a POST request:**

```bash
curl -X POST https://example.com/api
```

**Send JSON data:**

```bash
curl -X POST https://example.com/api/users \
    -H "Content-Type: application/json" \
    -d '{"name":"Alice","email":"alice@example.com"}'
```

**Display HTTP status code:**

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://example.com
```

**Display connection and transfer details:**

```bash
curl -v https://example.com
```

Avoid using `-k` or `--insecure` as a routine workaround for TLS certificate errors. It disables certificate verification.

# 🗁 HTTP Requests with wget

`wget` is useful for downloading files and retrieving web resources.

**Download a file:**

```bash
wget https://example.com/file.zip
```

**Save with a custom filename:**

```bash
wget -O archive.zip https://example.com/file.zip
```

**Download in the background:**

```bash
wget -b https://example.com/file.zip
```

**Continue an interrupted download:**

```bash
wget -c https://example.com/file.zip
```

**Limit download speed:**

```bash
wget --limit-rate=500k https://example.com/file.zip
```

**Set a download timeout:**

```bash
wget --timeout=10 https://example.com/file.zip
```

# 🗁 Check Open Ports and Network Connections

The `ss` command displays socket information.

**Display listening TCP and UDP sockets:**

```bash
ss -tuln
```

**Display listening sockets with process information:**

```bash
sudo ss -tulnp
```

**Display established TCP connections:**

```bash
ss -tn state established
```

**Check whether a service is listening on port 80:**

```bash
ss -tuln | grep ':80'
```

**Inspect a specific port:**

```bash
sudo ss -ltnp 'sport = :8080'
```

The `lsof` command can also identify processes using network ports.

```bash
sudo lsof -i :8080
```

**Display all network connections:**

```bash
sudo lsof -i -n -P
```

# 🗁 Check Remote Port Availability

Use `nc` (Netcat) to test whether a remote TCP port accepts connections.

**Check port 443:**

```bash
nc -zv example.com 443
```

**Check multiple ports:**

```bash
nc -zv example.com 80 443
```

**Set a connection timeout:**

```bash
nc -zvw 5 example.com 443
```

**Check a port using Bash's `/dev/tcp`:**

```bash
if timeout 5 bash -c 'echo > /dev/tcp/example.com/443' 2>/dev/null; then
    echo "Port 443 is reachable"
else
    echo "Port 443 is unavailable"
fi
```

Bash `/dev/tcp` is a Bash-supported feature and requires the remote host and port to be reachable through a TCP connection.

# 🗁 Trace Network Routes

Use `traceroute` to inspect the path packets take toward a destination.

**Trace a domain:**

```bash
traceroute google.com
```

**Trace using TCP probes:**

```bash
traceroute -T -p 443 google.com
```

**Use `tracepath` as an alternative:**

```bash
tracepath google.com
```

Some routers do not respond to traceroute probes, so missing hops do not necessarily indicate a network failure.

# 🗁 Retrieve Public IP Address

A public IP lookup service can report the public-facing IP address used by the system.

**Using cURL:**

```bash
curl -s https://api.ipify.org
```

**Display a newline after the result:**

```bash
curl -s https://api.ipify.org && echo
```

**Using wget:**

```bash
wget -qO- https://api.ipify.org
```

The returned address may belong to a router, proxy, VPN, or other network gateway rather than the computer's local interface.

# 🗁 Network Interface and DNS Configuration

On systems using NetworkManager, `nmcli` can inspect network configuration.

**Display available connections:**

```bash
nmcli connection show
```

**Display active connections:**

```bash
nmcli connection show --active
```

**Display device status:**

```bash
nmcli device status
```

**Display detailed device information:**

```bash
nmcli device show
```

**Display DNS configuration:**

```bash
resolvectl status
```

**Query DNS through systemd-resolved:**

```bash
resolvectl query example.com
```

The availability of these commands depends on the Linux distribution and network management services.

# 🗁 Bash Networking Variables

Store hostnames, ports, and URLs in variables to make scripts reusable.

```bash
#!/usr/bin/env bash

HOST="example.com"
PORT=443
URL="https://example.com"

echo "Checking host: $HOST"
echo "Checking port: $PORT"
echo "Checking URL: $URL"
```

**Use variables in a connectivity check:**

```bash
#!/usr/bin/env bash

HOST="8.8.8.8"

if ping -c 2 -W 3 "$HOST" >/dev/null 2>&1; then
    echo "$HOST is reachable"
else
    echo "$HOST is unreachable"
fi
```

Always quote variable expansions unless intentional word splitting or glob expansion is required.

# 🗁 Network Connectivity Script

Create a reusable script that checks DNS resolution and network connectivity.

```bash
#!/usr/bin/env bash

set -u

HOST="${1:-google.com}"

echo "Network diagnostic for: $HOST"
echo

echo "Checking DNS resolution..."

if getent hosts "$HOST" >/dev/null 2>&1; then
    echo "DNS resolution: SUCCESS"
else
    echo "DNS resolution: FAILED"
fi

echo
echo "Checking network connectivity..."

if ping -c 2 -W 3 "$HOST" >/dev/null 2>&1; then
    echo "Connectivity: SUCCESS"
else
    echo "Connectivity: FAILED or ICMP blocked"
fi
```

Run the script:

```bash
chmod +x network-check.sh
./network-check.sh example.com
```

The script uses `getent` for name resolution and `ping` for an ICMP connectivity test.

# 🗁 HTTP Health Check Script

Use `curl` to check whether a web application responds with a successful HTTP status.

```bash
#!/usr/bin/env bash

set -u

URL="${1:-https://example.com}"
TIMEOUT=10

STATUS_CODE=$(
    curl -sS \
        --max-time "$TIMEOUT" \
        -o /dev/null \
        -w "%{http_code}" \
        "$URL"
) || {
    echo "Request failed: $URL"
    exit 1
}

if [[ "$STATUS_CODE" =~ ^2[0-9][0-9]$ ]]; then
    echo "Application is healthy: HTTP $STATUS_CODE"
else
    echo "Application returned HTTP $STATUS_CODE"
    exit 1
fi
```

Run:

```bash
chmod +x http-health-check.sh
./http-health-check.sh https://example.com
```

This example treats HTTP 2xx responses as healthy. Adapt the accepted status codes to the application's requirements.

# 🗁 Monitor Network Availability

A simple Bash loop can periodically check whether a remote host responds.

```bash
#!/usr/bin/env bash

HOST="8.8.8.8"
INTERVAL=5

while true; do
    TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')

    if ping -c 1 -W 2 "$HOST" >/dev/null 2>&1; then
        echo "[$TIMESTAMP] $HOST is UP"
    else
        echo "[$TIMESTAMP] $HOST is DOWN"
    fi

    sleep "$INTERVAL"
done
```

Stop monitoring with `Ctrl+C`.

For long-running monitoring, consider adding log rotation, alerting, and service supervision.

# 🗁 Save Network Diagnostic Results

Combine several commands to collect useful diagnostic information.

```bash
#!/usr/bin/env bash

set -u

OUTPUT_FILE="network-diagnostics-$(date '+%Y%m%d-%H%M%S').log"

{
    echo "Network Diagnostic Report"
    echo "Date: $(date)"
    echo

    echo "===== HOSTNAME ====="
    hostname
    echo

    echo "===== IP ADDRESSES ====="
    ip -brief addr
    echo

    echo "===== ROUTING TABLE ====="
    ip route
    echo

    echo "===== DNS CONFIGURATION ====="
    if command -v resolvectl >/dev/null 2>&1; then
        resolvectl status
    elif [[ -f /etc/resolv.conf ]]; then
        cat /etc/resolv.conf
    fi
    echo

    echo "===== LISTENING PORTS ====="
    ss -tuln
    echo

    echo "===== INTERNET CONNECTIVITY ====="
    if ping -c 2 -W 3 8.8.8.8 >/dev/null 2>&1; then
        echo "IP connectivity: Available"
    else
        echo "IP connectivity: Failed or ICMP blocked"
    fi

    if getent hosts example.com >/dev/null 2>&1; then
        echo "DNS resolution: Available"
    else
        echo "DNS resolution: Failed"
    fi

} > "$OUTPUT_FILE" 2>&1

echo "Diagnostic report saved to: $OUTPUT_FILE"
```

The report includes interface information, routing, DNS configuration, listening ports, and basic connectivity tests.

# 🗁 Common Network Troubleshooting Workflow

Use a layered troubleshooting approach to isolate network failures.

```mermaid
flowchart TD
    A["Start Network Troubleshooting"] --> B["Check Network Interface"]
    B --> C{"Interface Active?"}
    C -->|No| D["Inspect Cable, Wi-Fi and Interface Configuration"]
    C -->|Yes| E["Check IP Configuration"]
    E --> F{"Valid IP Address?"}
    F -->|No| G["Inspect DHCP and Network Configuration"]
    F -->|Yes| H["Ping Default Gateway"]
    H --> I{"Gateway Reachable?"}
    I -->|No| J["Investigate Local Network"]
    I -->|Yes| K["Test External IP Connectivity"]
    K --> L{"External IP Reachable?"}
    L -->|No| M["Investigate Router, Firewall or ISP"]
    L -->|Yes| N["Test DNS Resolution"]
    N --> O{"DNS Working?"}
    O -->|No| P["Investigate DNS Configuration"]
    O -->|Yes| Q["Test Application and Service Ports"]
    Q --> R["Review Application, Firewall and Service Logs"]
```

Recommended diagnostic sequence:

1. Inspect network interfaces with `ip addr`.
2. Verify the default route with `ip route`.
3. Test the local gateway using `ping`.
4. Test external IP connectivity.
5. Verify DNS resolution with `getent` or `dig`.
6. Test the required application port with `nc`.
7. Inspect listening services using `ss`.
8. Review firewall rules and application logs.

# 🗁 Common Networking Commands Reference

| Command | Purpose |
|---|---|
| `ip addr` | Display IP addresses |
| `ip link` | Display network interfaces |
| `ip route` | Display routing information |
| `ping` | Test ICMP connectivity |
| `hostname -I` | Display local IP addresses |
| `getent hosts` | Resolve hostnames |
| `nslookup` | Perform DNS lookups |
| `dig` | Query DNS records |
| `curl` | Transfer data and make HTTP requests |
| `wget` | Download files |
| `ss -tuln` | Display listening sockets |
| `lsof -i` | Display network connections |
| `nc` | Test TCP connections |
| `traceroute` | Trace network paths |
| `tracepath` | Discover network paths |
| `nmcli` | Manage NetworkManager connections |
| `resolvectl` | Inspect and query systemd-resolved DNS |

# 🗁 Best Practices

* Use command timeouts to prevent scripts from hanging indefinitely.
* Quote variables containing hostnames, URLs, and other user-provided values.
* Check command exit statuses instead of assuming that a command succeeded.
* Use `curl -sS` when scripts need quiet output while preserving error messages.
* Avoid relying exclusively on `ping`; ICMP traffic may be blocked.
* Distinguish DNS failures from IP connectivity failures.
* Avoid hardcoding credentials, API tokens, or passwords in scripts.
* Validate user-provided hostnames, URLs, and port numbers before using them.
* Use HTTPS for web requests whenever supported.
* Log diagnostic output with timestamps for troubleshooting.
* Check command availability before using optional utilities.
* Use appropriate permissions for commands that require administrative access.

# 🗁 Related Topics

* [Bash Processes](./08-processes.md)
* [Bash System Administration](./10-system-administration.md)
* [Bash Functions](./04-functions.md)
* [Bash Text Processing](./07-text-processing.md)
