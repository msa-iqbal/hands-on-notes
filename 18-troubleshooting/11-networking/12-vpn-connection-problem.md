# VPN Connection Problem

A VPN (Virtual Private Network) connection problem occurs when a device cannot establish, maintain, or correctly use an encrypted network tunnel to a remote network or VPN gateway.

VPNs are commonly used for secure remote access, site-to-site connectivity, private network communication, cloud connectivity, and protection of data in transit.

VPN failures can originate from incorrect client configuration, authentication problems, unavailable VPN gateways, firewall restrictions, routing conflicts, DNS issues, certificate errors, protocol incompatibility, or tunnel instability.

This guide explains how to diagnose and resolve common VPN connection problems on Linux, Windows, and network infrastructure.

# 🗁 Common Symptoms

* VPN client cannot connect to the VPN server.
* VPN authentication repeatedly fails.
* VPN connection establishes but disconnects frequently.
* VPN connects successfully but internet access stops working.
* Internal company servers are unreachable after connecting.
* Remote users cannot access shared folders or internal applications.
* DNS resolution fails while the VPN is active.
* VPN traffic experiences high latency or packet loss.
* VPN client reports TLS, certificate, or negotiation errors.
* VPN tunnel is established but no traffic passes through it.
* Only some internal subnets are accessible.
* VPN connection works from one network but fails from another.
* VPN connection fails behind a NAT device.
* Site-to-site VPN tunnel remains down.
* VPN throughput is significantly lower than expected.

# 🗁 Understanding VPN Connection Types

Different VPN technologies use different protocols, ports, authentication mechanisms, and tunnel architectures.

| VPN Type | Description | Common Use |
|---|---|---|
| Remote-access VPN | Connects an individual device to a private network | Employee remote access |
| Site-to-site VPN | Connects two or more networks through encrypted tunnels | Branch office connectivity |
| IPsec VPN | Uses IPsec protocols to protect IP traffic | Enterprise and site-to-site VPNs |
| OpenVPN | Uses TLS-based authentication and encrypted tunnels | Remote access and site-to-site |
| WireGuard | Uses modern cryptography and a lightweight tunnel protocol | Remote access and network connectivity |
| SSL/TLS VPN | Provides VPN access using TLS-based mechanisms | Remote workforce access |
| L2TP/IPsec | Combines L2TP tunneling with IPsec encryption | Legacy remote access |

# 🗁 How a Remote-Access VPN Works

A remote-access VPN creates an encrypted tunnel between a client device and a VPN gateway.

```mermaid
flowchart TD
    A["Remote Client"] --> B["Internet"]
    B --> C["VPN Gateway"]
    C --> D["Authentication"]
    D --> E{"Authentication Successful?"}
    E -->|Yes| F["Encrypted VPN Tunnel"]
    E -->|No| G["Connection Rejected"]
    F --> H["Private Network"]
    H --> I["Internal Applications and Servers"]
```

# 🗁 How a Site-to-Site VPN Works

A site-to-site VPN securely connects two private networks over an untrusted network.

```mermaid
flowchart LR
    A["Branch Office LAN"] --> B["Branch VPN Gateway"]
    B --> C["Encrypted Tunnel"]
    C --> D["Head Office VPN Gateway"]
    D --> E["Head Office LAN"]
```

# 🗁 Common Causes

| Cause | Description |
|---|---|
| Incorrect VPN server address | Client connects to an invalid hostname or IP |
| VPN service unavailable | VPN gateway or daemon is stopped |
| Authentication failure | Username, password, certificate, or key is invalid |
| Expired certificate | Certificate validity period has ended |
| Incorrect pre-shared key | IPsec peers use different PSKs |
| Firewall blocking | Required VPN protocol or traffic is blocked |
| NAT traversal problem | NAT device interferes with VPN negotiation or traffic |
| Protocol mismatch | Client and server use incompatible VPN settings |
| Encryption mismatch | Peers cannot agree on cryptographic parameters |
| Routing conflict | Local and remote networks overlap |
| Missing route | VPN client does not have a route to the private network |
| DNS problem | Internal DNS servers are unavailable or incorrectly configured |
| MTU problem | Packets exceed the supported tunnel path MTU |
| IP address pool exhausted | VPN gateway cannot assign another client address |
| Keepalive failure | Tunnel is removed after missed keepalive or dead-peer checks |
| Time synchronization issue | Authentication or certificate validation fails because of incorrect system time |
| Split-tunneling error | Traffic follows an unintended network path |
| Server resource exhaustion | VPN gateway lacks CPU, memory, or connection capacity |

# 🗁 Troubleshooting Workflow

Use a layered approach to isolate the failure.

```mermaid
flowchart TD
    A["Identify VPN Type and Symptoms"] --> B["Verify VPN Server Address"]
    B --> C["Check Internet Connectivity"]
    C --> D["Test VPN Gateway Reachability"]
    D --> E["Check Required Ports and Protocols"]
    E --> F["Inspect Authentication and Certificates"]
    F --> G["Review VPN Logs"]
    G --> H["Verify Tunnel Establishment"]
    H --> I["Inspect Routes, DNS and Firewall"]
    I --> J["Check MTU and Packet Flow"]
    J --> K["Apply Targeted Correction"]
    K --> L["Retest VPN and Internal Services"]
```

# 🗁 Step 1: Identify the VPN Type and Configuration

Before changing anything, identify the VPN technology and collect its configuration details.

Record:

* VPN type and protocol.
* VPN server hostname or public IP address.
* VPN server port.
* Client operating system.
* VPN client software and version.
* Authentication method.
* Assigned VPN client address.
* Local network subnet.
* Remote network subnet.
* Connection time and failure time.
* Exact error message.
* Whether the VPN worked previously.

Example:

```text
VPN Type:          WireGuard
VPN Server:        vpn.example.com
VPN Endpoint Port: 51820/UDP
Client OS:         Ubuntu
Remote Network:    10.20.0.0/16
VPN Client IP:     10.100.0.10/32
Authentication:   Public/Private Key
```

Do not share private keys, passwords, or pre-shared secrets when collecting diagnostic information.

# 🗁 Step 2: Verify Internet Connectivity

A VPN cannot normally connect if the client has no working path to the VPN gateway.

Check the client IP configuration:

Linux:

```bash
ip address
```

Windows:

```powershell
ipconfig /all
```

Test the default gateway:

```bash
ping -c 4 192.168.1.1
```

On Windows:

```powershell
ping 192.168.1.1
```

Test external connectivity:

```bash
ping -c 4 1.1.1.1
```

Check DNS resolution:

```bash
getent hosts vpn.example.com
```

If the local internet connection is unavailable, resolve that issue before troubleshooting the VPN tunnel.

Ping may be blocked by the destination or network firewall, so use additional connectivity tests rather than relying on ping alone.

# 🗁 Step 3: Verify VPN Server Availability

Confirm that the VPN server hostname resolves to the expected public IP address.

```bash
dig vpn.example.com
```

Alternatively:

```bash
nslookup vpn.example.com
```

Check whether the VPN server is reachable.

For TCP-based VPN services:

```bash
nc -vz vpn.example.com 443
```

On Windows:

```powershell
Test-NetConnection vpn.example.com -Port 443
```

A successful TCP test is useful for TCP-based VPN services, but it does not establish that the VPN authentication or tunnel negotiation will succeed.

For UDP-based VPN services, a generic TCP port test is not applicable. Use VPN-specific diagnostics, server logs, and packet capture to verify traffic.

# 🗁 Step 4: Check VPN Service Status

On a Linux VPN server, inspect the relevant service.

For OpenVPN:

```bash
sudo systemctl status openvpn-server@server
```

The service unit name depends on the distribution and installation method.

For WireGuard:

```bash
sudo systemctl status wg-quick@wg0
```

Inspect listening sockets:

```bash
sudo ss -lntup
```

Inspect recent logs:

```bash
sudo journalctl -u wg-quick@wg0 -n 100
```

For OpenVPN:

```bash
sudo journalctl -u openvpn-server@server -n 100
```

On Windows, inspect VPN-related services:

```powershell
Get-Service | Where-Object {
    $_.Name -match "Ras|IKE|PolicyAgent"
}
```

Confirm that the relevant VPN service is running and that the expected protocol and port are configured.

# 🗁 Step 5: Check Firewall Rules and VPN Ports

VPN technologies use different transport protocols and ports.

| VPN Technology | Common Protocol | Common Port |
|---|---|---|
| OpenVPN | UDP | 1194 |
| OpenVPN | TCP | 1194 |
| WireGuard | UDP | 51820 |
| IPsec IKE | UDP | 500 |
| IPsec NAT-T | UDP | 4500 |
| L2TP | UDP | 1701 |
| IKEv2 | UDP | 500 and 4500 |
| SSTP | TCP | 443 |

These are common defaults, not mandatory values. Actual ports depend on server configuration.

IPsec may also use ESP (IP protocol 50), which is not a TCP or UDP port. Native IPsec traffic must be handled correctly by intervening firewalls and NAT devices.

Inspect Linux firewall rules:

```bash
sudo nft list ruleset
```

For iptables-based systems:

```bash
sudo iptables -L -n -v
```

Check UFW:

```bash
sudo ufw status verbose
```

For Windows:

```powershell
Get-NetFirewallProfile
Get-NetFirewallRule -Enabled True
```

Verify that the required VPN protocol, ports, and return traffic are permitted.

# 🗁 Step 6: Troubleshoot VPN Authentication

Authentication problems are a common reason for VPN connection failures.

Possible authentication methods include:

* Username and password.
* Public-key authentication.
* Digital certificates.
* Pre-shared keys.
* Multi-factor authentication.
* RADIUS authentication.
* LDAP or Active Directory integration.
* Kerberos-based authentication.

Check:

* Username and password accuracy.
* Account lockout status.
* Password expiration.
* VPN account authorization.
* Certificate validity.
* Certificate trust chain.
* Certificate subject and identity matching.
* Pre-shared key consistency.
* Multi-factor authentication status.
* Authentication server availability.
* System date and time.

On Linux, check system time:

```bash
timedatectl
```

Incorrect time can cause certificate validation and time-sensitive authentication failures.

Do not repeatedly attempt authentication with potentially incorrect credentials if the account has an automatic lockout policy.

# 🗁 Step 7: Troubleshoot Certificate Problems

Certificate-based VPNs require valid certificates and trusted certificate authorities.

Common certificate problems include:

* Expired client certificate.
* Expired server certificate.
* Untrusted certificate authority.
* Incorrect certificate purpose or extended key usage.
* Certificate hostname mismatch.
* Missing intermediate certificate.
* Revoked certificate.
* Incorrect certificate/key pairing.

Inspect a certificate:

```bash
openssl x509 -in client.crt -noout -text
```

Check its validity dates:

```bash
openssl x509 -in client.crt -noout -dates
```

Inspect the subject:

```bash
openssl x509 -in client.crt -noout -subject -issuer
```

For OpenVPN, verify that the client and server use compatible certificate authorities and that certificate validation settings are correct.

For IKEv2, confirm that the certificate identity matches the expected VPN server identity.

Renew or replace certificates through the organization's approved certificate management process.

# 🗁 Step 8: Check IP Address Assignment

A VPN server generally assigns an address to each connected client from a configured VPN address pool.

After connection, inspect the assigned interface.

Linux:

```bash
ip address
```

Windows:

```powershell
ipconfig /all
```

Check:

* Whether the VPN interface exists.
* Whether the interface is up.
* Whether an IP address was assigned.
* Whether the subnet mask or prefix is correct.
* Whether the gateway and routes are appropriate.
* Whether the address conflicts with another network.

For a Linux VPN server, inspect the address pool configuration and connected client information.

If the pool is exhausted, remove stale sessions where appropriate or expand the pool after checking subnet overlap and address allocation policies.

# 🗁 Step 9: Check VPN Routing

A VPN can connect successfully while traffic to internal networks still fails.

Inspect the routing table.

Linux:

```bash
ip route
```

Windows:

```powershell
route print
```

Inspect a specific destination route on Linux:

```bash
ip route get 10.20.10.10
```

Check whether the expected remote network is routed through the VPN interface.

Example:

```text
10.20.0.0/16 dev tun0
```

The interface name depends on the VPN technology and operating system.

Common routing problems include:

* Missing route to the remote subnet.
* Incorrect route metric.
* Overlapping local and remote subnets.
* Incorrect default route.
* Missing return route on the remote network.
* Incorrect policy-based routing.
* Split-tunnel configuration errors.

For a site-to-site VPN, verify that both gateways have routes to the networks behind the opposite gateway.

A tunnel can be established while routing remains incorrect.

# 🗁 Step 10: Check Subnet Overlap

Subnet overlap is a frequent problem in remote-access VPNs.

Example:

```text
Local Network:   192.168.1.0/24
Remote Network:  192.168.1.0/24
```

Both networks use the same subnet.

When a remote user connects, the operating system may route packets to the local network instead of the VPN tunnel.

A better design uses distinct address ranges:

```text
Local Network:   192.168.10.0/24
Remote Network:  10.20.0.0/16
VPN Client Pool: 10.100.0.0/24
```

Resolve overlapping networks through network renumbering, carefully designed NAT, or an approved routing architecture.

Renumbering is generally preferable for long-term network design because it avoids additional routing complexity.

# 🗁 Step 11: Troubleshoot DNS Resolution

VPN clients may need to use internal DNS servers to resolve private hostnames.

Check the DNS configuration after connecting.

Linux:

```bash
resolvectl status
```

Check name resolution:

```bash
getent hosts internal.example.local
```

Use `nslookup` to query a specific DNS server:

```bash
nslookup internal.example.local 10.20.0.53
```

Windows:

```powershell
ipconfig /all
```

Flush the DNS cache:

Linux systems using systemd-resolved:

```bash
sudo resolvectl flush-caches
```

Windows:

```powershell
ipconfig /flushdns
```

Investigate:

* Internal DNS server address.
* DNS server reachability through the tunnel.
* DNS search domains.
* Split-DNS configuration.
* DNS routing policies.
* Firewall rules for DNS traffic.
* DNS suffix configuration.

DNS traffic normally uses UDP port 53, with TCP port 53 also required for certain responses and operations.

# 🗁 Step 12: Check Split Tunneling

Split tunneling determines which traffic passes through the VPN and which traffic uses the client's normal internet connection.

In a full-tunnel configuration, most or all traffic is routed through the VPN.

In a split-tunnel configuration, only selected destinations use the VPN.

```mermaid
flowchart TD
    A["Client Traffic"] --> B{"Destination"}
    B -->|"Internal Network"| C["VPN Tunnel"]
    B -->|"Public Internet"| D["Local Internet Gateway"]
    C --> E["Corporate Network"]
    D --> F["Public Internet"]
```

Check:

* Allowed IP ranges.
* Default route configuration.
* DNS routing.
* Local network access policy.
* Route metrics.
* VPN client profile settings.

A missing route can prevent access to internal services, while an unintended full-tunnel route can redirect all internet traffic through the VPN gateway.

# 🗁 Step 13: Troubleshoot IPsec VPN Negotiation

IPsec VPNs commonly use IKE to establish security associations and negotiate cryptographic parameters.

Typical IPsec connection problems include:

* IKE negotiation failure.
* Incorrect pre-shared key.
* Certificate authentication failure.
* Encryption algorithm mismatch.
* Integrity algorithm mismatch.
* Diffie-Hellman group mismatch.
* IKE version mismatch.
* Incorrect local or remote identity.
* Traffic selector mismatch.
* NAT traversal failure.
* Firewall blocking IKE or ESP traffic.

Check the IKE service and logs.

On systems using strongSwan:

```bash
sudo systemctl status strongswan
```

The service name can vary by distribution.

Inspect logs:

```bash
sudo journalctl -u strongswan -n 100
```

Check IPsec security associations:

```bash
sudo ipsec statusall
```

Depending on the strongSwan installation, the command may be:

```bash
sudo swanctl --list-sas
```

Check for matching parameters on both peers:

* IKE version.
* Authentication method.
* Encryption algorithm.
* Integrity algorithm.
* Diffie-Hellman group.
* Lifetime settings.
* Local and remote identities.
* Traffic selectors.

Both peers must have compatible proposals and policies.

# 🗁 Step 14: Troubleshoot WireGuard VPN

WireGuard uses public-key authentication and encrypted UDP tunnels.

Check the interface:

```bash
sudo wg show
```

Check the interface status:

```bash
ip address show wg0
```

Check routes:

```bash
ip route
```

Inspect the service:

```bash
sudo systemctl status wg-quick@wg0
```

Important WireGuard configuration fields include:

```ini
[Interface]
Address = 10.100.0.10/24
PrivateKey = <CLIENT_PRIVATE_KEY>

[Peer]
PublicKey = <SERVER_PUBLIC_KEY>
Endpoint = vpn.example.com:51820
AllowedIPs = 10.20.0.0/16
PersistentKeepalive = 25
```

The values above are illustrative. Do not copy placeholder keys into a real configuration.

Check:

* Client private key.
* Server public key.
* Endpoint hostname and port.
* Server peer configuration.
* Allowed IP ranges.
* UDP connectivity.
* Firewall rules.
* Server forwarding and routing.
* Latest handshake time.
* Transfer counters.

If `wg show` displays no recent handshake, investigate endpoint reachability, UDP filtering, key pairing, and peer configuration.

A successful handshake does not prove that routes, DNS, or backend forwarding are correct.

`PersistentKeepalive` can help maintain NAT mappings for peers behind NAT. It is not a universal fix for every connection problem.

# 🗁 Step 15: Troubleshoot OpenVPN

OpenVPN commonly uses TLS for authentication and key negotiation.

Check the client configuration:

```text
client
dev tun
proto udp
remote vpn.example.com 1194
resolv-retry infinite
nobind
persist-key
persist-tun
remote-cert-tls server
verb 3
```

This is a simplified example. A production configuration may require additional certificate, cipher, authentication, and routing directives.

Start the client with increased logging:

```bash
sudo openvpn --config client.ovpn --verb 4
```

Inspect logs for:

* TLS handshake failure.
* Certificate verification failure.
* Authentication failure.
* Connection timeout.
* Server rejection.
* Route installation failure.
* Address pool exhaustion.
* Data channel negotiation failure.

Check the server logs as well. Client-side messages alone may not identify the root cause.

# 🗁 Step 16: Troubleshoot NAT Traversal

VPN clients frequently connect from networks behind NAT devices.

IPsec NAT Traversal (NAT-T) encapsulates ESP traffic inside UDP to support communication across NAT devices.

Common NAT-related problems include:

* UDP port 500 blocked.
* UDP port 4500 blocked.
* ESP protocol blocked.
* Incorrect NAT configuration.
* Multiple layers of NAT.
* Expired NAT mappings.
* Incompatible NAT-T settings.

For IPsec, verify that the network path supports IKE and NAT-T as required.

For WireGuard and OpenVPN over UDP, confirm that the configured UDP endpoint port is permitted and that NAT mappings remain active.

Check the public endpoint address and ensure that port forwarding, if required, targets the correct VPN gateway.

# 🗁 Step 17: Investigate MTU and Fragmentation Problems

VPN encapsulation adds overhead to network packets.

The effective packet size inside a VPN tunnel is therefore smaller than the underlying network MTU.

If packets exceed the supported path MTU, fragmentation or packet loss may occur.

Symptoms include:

* VPN connects but large websites do not load.
* Small requests work but file transfers fail.
* SSH connects but interactive sessions freeze.
* HTTPS requests stall.
* Large packets disappear while smaller packets succeed.

Check the interface MTU:

```bash
ip link show
```

Test a path with a controlled packet size:

```bash
ping -M do -s 1372 10.20.10.10
```

The correct packet size depends on the path MTU and IP header size. Adjust the test size gradually.

On Windows:

```powershell
ping -f -l 1372 10.20.10.10
```

If the path has an MTU problem, review:

* Physical interface MTU.
* Tunnel interface MTU.
* Encapsulation overhead.
* Path MTU discovery.
* ICMP fragmentation-needed handling.
* MSS clamping where appropriate.

Change MTU or MSS settings only after confirming the path limitation and understanding the effect on the tunnel.

# 🗁 Step 18: Check IP Forwarding on the VPN Server

A VPN server may establish tunnels but fail to forward traffic between the VPN interface and internal network.

Check IPv4 forwarding on Linux:

```bash
sysctl net.ipv4.ip_forward
```

Enable forwarding temporarily:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

For persistent configuration, inspect:

```text
/etc/sysctl.conf
```

Set:

```ini
net.ipv4.ip_forward=1
```

Apply the configuration:

```bash
sudo sysctl -p
```

Also verify:

* Firewall forwarding rules.
* Routing between VPN and LAN.
* Return routes to the VPN client pool.
* NAT rules if required by the network design.
* Network interface configuration.

Enabling forwarding alone does not create the required firewall permissions or return routes.

# 🗁 Step 19: Inspect VPN Logs and Packet Flow

Logs help distinguish authentication, negotiation, routing, and data-plane failures.

For a Linux VPN server:

```bash
sudo journalctl -f
```

For WireGuard:

```bash
sudo wg show
```

For OpenVPN:

```bash
sudo journalctl -u openvpn-server@server -f
```

For strongSwan:

```bash
sudo journalctl -u strongswan -f
```

Capture VPN-related traffic:

```bash
sudo tcpdump -ni any 'udp port 500 or udp port 4500'
```

For WireGuard:

```bash
sudo tcpdump -ni any udp port 51820
```

For OpenVPN using UDP port 1194:

```bash
sudo tcpdump -ni any udp port 1194
```

For TCP-based OpenVPN:

```bash
sudo tcpdump -ni any tcp port 1194
```

Observe whether packets:

* Leave the client.
* Reach the VPN gateway.
* Receive responses.
* Complete negotiation.
* Pass through the tunnel.
* Reach the destination network.

Packet captures should be performed with appropriate access controls because they may contain sensitive network metadata.

# 🗁 Step 20: Troubleshoot VPN Connection Drops

Frequent disconnections can result from:

* Unstable internet connectivity.
* Packet loss.
* NAT mapping expiration.
* VPN gateway overload.
* Dead-peer detection.
* Keepalive configuration.
* Idle timeout policies.
* Authentication session expiration.
* Network interface power management.
* Wi-Fi roaming.
* Firewall session timeouts.

Check client and server logs at the time of disconnection.

For WireGuard, review handshake timestamps and transfer counters:

```bash
sudo wg show
```

For OpenVPN, inspect keepalive, ping, and timeout messages.

For IPsec, inspect Dead Peer Detection (DPD) and IKE rekey logs.

Avoid increasing timeouts blindly. Determine whether the tunnel is failing because of packet loss, NAT expiration, peer failure, or policy before changing timer values.

# 🗁 Step 21: Troubleshoot VPN Performance

VPN throughput can be affected by encryption overhead, gateway resources, network quality, and routing.

Check server CPU usage:

```bash
top
```

Check memory:

```bash
free -h
```

Check interface statistics:

```bash
ip -s link
```

Check active connections:

```bash
ss -s
```

Test latency to the remote gateway:

```bash
ping -c 10 10.20.0.1
```

Measure throughput using an approved test endpoint, such as `iperf3`.

On the remote server:

```bash
iperf3 -s
```

On the VPN client:

```bash
iperf3 -c 10.20.0.10
```

For reverse-direction testing:

```bash
iperf3 -c 10.20.0.10 -R
```

Investigate:

* VPN gateway CPU saturation.
* Encryption performance.
* Bandwidth limits.
* Packet loss.
* MTU mismatch.
* Congested WAN links.
* Poor routing.
* Excessive concurrent sessions.
* Slow internal application servers.

# 🗁 Step 22: Verify the VPN Connection

After applying corrections, verify both tunnel establishment and actual application connectivity.

Check:

1. VPN client reports connected.
2. VPN interface has the expected IP address.
3. VPN server shows an active session.
4. Authentication succeeds.
5. Tunnel negotiation completes.
6. Remote routes are installed.
7. Internal DNS resolution works.
8. Internal servers are reachable.
9. Application ports are accessible.
10. Internet access behaves according to the VPN policy.
11. No repeated disconnections occur.
12. Logs show no recurring errors.

A connected status alone does not prove that the complete VPN data path works.

# 🗁 Example: Diagnosing a WireGuard Connection Without a Handshake

Assume a remote employee cannot connect to a WireGuard server.

Client configuration:

```ini
[Interface]
Address = 10.100.0.10/24
PrivateKey = <CLIENT_PRIVATE_KEY>

[Peer]
PublicKey = <SERVER_PUBLIC_KEY>
Endpoint = vpn.example.com:51820
AllowedIPs = 10.20.0.0/16
PersistentKeepalive = 25
```

First inspect the client state:

```bash
sudo wg show
```

If no recent handshake appears, verify DNS:

```bash
getent hosts vpn.example.com
```

Check the configured endpoint and UDP traffic:

```bash
sudo tcpdump -ni any udp port 51820
```

On the server, inspect the WireGuard interface:

```bash
sudo wg show
```

Check the service:

```bash
sudo systemctl status wg-quick@wg0
```

Verify:

* Correct client public key is registered on the server.
* Client uses the server's correct public key.
* Endpoint address and port are correct.
* UDP port is permitted.
* Server is listening on the expected interface.
* NAT and port-forwarding rules are correct.

After correcting the issue, check for a new handshake:

```bash
sudo wg show
```

Then test the remote network:

```bash
ping -c 4 10.20.0.1
```

If the handshake succeeds but internal connectivity fails, investigate `AllowedIPs`, routes, forwarding, firewall rules, and return paths.

# 🗁 Example: VPN Connects but Internal Servers Are Unreachable

Assume a user successfully connects to a corporate VPN but cannot access an internal web server.

Expected network:

```text
VPN Client:       10.100.0.10
Corporate LAN:    10.20.0.0/16
Internal DNS:     10.20.0.53
Web Server:       10.20.10.20
```

Check the VPN interface:

```bash
ip address
```

Check the route:

```bash
ip route get 10.20.10.20
```

Test connectivity:

```bash
ping -c 4 10.20.10.20
```

Test the application port:

```bash
nc -vz 10.20.10.20 443
```

Check DNS:

```bash
nslookup intranet.example.local 10.20.0.53
```

If the route is missing, correct the VPN client route configuration or server-pushed route.

If the route exists but traffic fails, investigate:

* VPN server forwarding.
* Internal firewall rules.
* Return route to `10.100.0.0/24`.
* Destination server availability.
* DNS configuration.

# 🗁 Common Mistakes to Avoid

* Assuming that a connected VPN guarantees internal network access.
* Ignoring local and remote subnet overlap.
* Opening unrelated firewall ports.
* Confusing TCP and UDP connectivity tests.
* Treating ESP as a TCP or UDP port.
* Sharing private keys or pre-shared secrets during troubleshooting.
* Disabling certificate validation to bypass TLS errors.
* Changing encryption proposals without checking both peers.
* Ignoring return routes.
* Assuming a successful handshake means application traffic works.
* Changing MTU values without testing.
* Disabling the firewall completely.
* Restarting a production VPN gateway without checking active sessions.
* Modifying NAT rules without understanding the traffic path.
* Ignoring DNS behavior under split tunneling.

# 🗁 Prevention and Best Practices

* Maintain accurate VPN configuration documentation.
* Use strong authentication and modern cryptographic settings.
* Protect private keys and certificate material.
* Monitor VPN gateway availability.
* Monitor tunnel status and connection counts.
* Keep VPN clients and server software updated.
* Use non-overlapping private network ranges.
* Maintain correct routing in both directions.
* Configure DNS settings consistently.
* Review split-tunneling policies.
* Validate firewall and NAT rules.
* Monitor certificate expiration.
* Synchronize system clocks.
* Monitor packet loss and latency.
* Maintain appropriate MTU and MSS settings.
* Back up VPN configurations securely.
* Test failover and recovery procedures.
* Document changes to authentication, routing, and tunnel policies.
* Review VPN logs for repeated failures and suspicious activity.

# 🗁 Troubleshooting Checklist

* [ ] Identify the VPN type and client software.
* [ ] Record the exact error message.
* [ ] Verify local internet connectivity.
* [ ] Check VPN server hostname and IP address.
* [ ] Confirm the VPN service is running.
* [ ] Verify required TCP/UDP ports and protocols.
* [ ] Inspect firewall and NAT rules.
* [ ] Check authentication credentials and account status.
* [ ] Verify certificate validity and trust.
* [ ] Confirm VPN address assignment.
* [ ] Inspect client and server routing tables.
* [ ] Check for overlapping subnets.
* [ ] Verify DNS server configuration.
* [ ] Review split-tunneling settings.
* [ ] Inspect IPsec, OpenVPN, or WireGuard logs.
* [ ] Check tunnel handshake and security associations.
* [ ] Verify IP forwarding and return routes.
* [ ] Investigate MTU and fragmentation.
* [ ] Check for packet loss and connection drops.
* [ ] Verify access to internal applications.
* [ ] Confirm internet access follows the intended policy.
* [ ] Document the root cause and corrective action.

# 🗁 Summary

VPN connection problems can originate from client configuration, authentication, certificates, gateway availability, firewall restrictions, NAT traversal, routing, DNS, MTU, or tunnel instability.

Effective troubleshooting requires separating tunnel establishment from data-plane connectivity. Verify the VPN session first, then examine IP addressing, routes, DNS, forwarding, and application access.

Apply targeted corrections, preserve security controls, and validate connectivity from the client through the VPN gateway to the intended destination.
