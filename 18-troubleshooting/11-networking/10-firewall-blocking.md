# Firewall Blocking

Firewall blocking occurs when a firewall rule prevents network traffic from reaching its intended destination or returning to its source. Firewalls enforce security policies by inspecting network packets and deciding whether to allow, reject, or silently drop them.

A firewall can operate on an endpoint, server, router, network gateway, cloud platform, or dedicated security appliance. Incorrect rules, missing exceptions, wrong interface assignments, address mismatches, and state-tracking problems can interrupt otherwise healthy network communication.

This guide explains how to identify, diagnose, and resolve firewall-related connectivity problems on Linux, Windows, and network devices.

# 🗁 Common Symptoms

* A website or application is unreachable even though the server is running.
* A TCP connection times out or is refused.
* Ping works, but a specific application cannot connect.
* A service is accessible from localhost but not from another device.
* A server is reachable from one subnet but blocked from another.
* SSH, RDP, database, or remote-management connections fail.
* A newly deployed application cannot communicate with an external API.
* VPN users cannot access internal resources.
* Incoming connections fail while outgoing connections work.
* A firewall change causes unexpected connectivity problems.
* Some ports work while others are blocked.
* Application logs show connection failures without corresponding service errors.

# 🗁 How Firewall Blocking Works

A firewall evaluates network traffic against a set of security rules. Depending on the firewall implementation, rules may match:

* Source IP address.
* Destination IP address.
* Source port.
* Destination port.
* Transport protocol, such as TCP or UDP.
* Network interface or security zone.
* Connection state.
* Packet direction.
* Application identity.
* User or device identity.
* Network address or security policy.

The firewall then applies an action:

| Action | Behavior |
|---|---|
| ACCEPT / ALLOW | Permits the matching traffic |
| DROP | Silently discards the packet |
| REJECT | Discards the packet and may return an error |
| LOG | Records matching traffic, usually alongside another action |
| DENY | Blocks traffic according to the platform's policy |

A dropped packet often causes the application to wait until a connection timeout. A rejected packet may produce an immediate connection error.

# 🗁 Firewall Processing Overview

```mermaid
flowchart TD
    A["Network packet arrives"] --> B["Firewall inspects packet"]
    B --> C["Evaluate firewall rules"]
    C --> D{"Matching rule found?"}
    D -->|Yes| E{"Configured action"}
    D -->|No| F["Apply default policy"]
    E -->|Allow| G["Forward or deliver packet"]
    E -->|Drop| H["Discard packet"]
    E -->|Reject| I["Reject connection"]
    F --> J{"Default policy"}
    J -->|Allow| G
    J -->|Deny| H
```

Actual processing order depends on the firewall platform, rule chains, connection tracking, zones, and security policies.

# 🗁 Common Causes

| Cause | Description |
|---|---|
| Missing allow rule | Required traffic is not explicitly permitted |
| Incorrect port | Firewall rule uses the wrong destination port |
| Wrong protocol | TCP is allowed while the application requires UDP, or vice versa |
| Incorrect source address | The permitted source IP or subnet does not match the client |
| Incorrect destination address | Rule targets the wrong server or virtual IP |
| Wrong interface or zone | Traffic enters through an interface with a different security policy |
| Default-deny policy | Unmatched traffic is blocked |
| Rule ordering | An earlier deny rule matches before the intended allow rule |
| Stateful inspection | Connection state or asymmetric traffic causes packets to be rejected |
| Host firewall | Operating-system firewall blocks the application |
| Network firewall | Gateway or security appliance blocks forwarded traffic |
| NAT interaction | Firewall rules do not match the translated address or traffic direction |
| Application binding | Service listens only on localhost or another interface |
| Security software | Endpoint protection or EDR blocks the connection |
| Cloud security policy | Security groups, network ACLs, or cloud firewalls deny traffic |

# 🗁 Troubleshooting Workflow

Follow a structured process before changing firewall rules.

```mermaid
flowchart TD
    A["Identify affected application and destination"] --> B["Confirm service is running"]
    B --> C["Verify IP, port and protocol"]
    C --> D["Test local service"]
    D --> E["Test remote connectivity"]
    E --> F["Identify host or network firewall"]
    F --> G["Inspect matching firewall rules"]
    G --> H["Review logs and counters"]
    H --> I["Identify exact blocking rule"]
    I --> J["Apply minimum required change"]
    J --> K["Retest application and return traffic"]
    K --> L["Document and monitor"]
```

# 🗁 Step 1: Identify the Affected Connection

Collect the connection details before inspecting firewall rules.

Record:

* Source IP address.
* Destination IP address.
* Source network or subnet.
* Destination port.
* Transport protocol.
* Application or service name.
* Connection direction.
* Time of failure.
* Whether the problem affects one device or multiple devices.

Example:

```text
Source IP:       192.168.10.25
Destination IP:  192.168.20.50
Destination Port: 443
Protocol:        TCP
Application:     HTTPS
Direction:       Client to server
```

This information helps identify which firewall policies and network interfaces are involved.

# 🗁 Step 2: Confirm the Destination Service Is Running

A firewall is not necessarily responsible for every failed connection.

Verify that the destination application is running and listening on the expected port.

On Linux:

```bash
sudo ss -lntup
```

Check a specific TCP port:

```bash
sudo ss -lntp | grep ':443'
```

Check a UDP port:

```bash
sudo ss -lnup | grep ':53'
```

On Windows:

```powershell
Get-NetTCPConnection -State Listen
```

Check a specific port:

```powershell
Get-NetTCPConnection -LocalPort 443 -State Listen
```

If the service is not listening, investigate the application, service configuration, or binding address before changing firewall rules.

# 🗁 Step 3: Test the Service Locally

Test whether the application responds from the destination server itself.

For an HTTP or HTTPS service:

```bash
curl -I http://127.0.0.1:8080
```

For HTTPS:

```bash
curl -I https://127.0.0.1:443
```

Test a specific local TCP port:

```bash
nc -vz 127.0.0.1 8080
```

If the local test fails, the problem may be related to:

* Application startup.
* Incorrect port configuration.
* Service binding.
* Application-level access controls.
* Local dependencies.

If local access succeeds but remote access fails, inspect the service's listening address, host firewall, network firewall, and routing path.

# 🗁 Step 4: Test Remote Port Connectivity

From the client device, test the destination port.

Linux:

```bash
nc -vz 192.168.20.50 443
```

Windows PowerShell:

```powershell
Test-NetConnection 192.168.20.50 -Port 443
```

Example output:

```text
ComputerName     : 192.168.20.50
RemoteAddress    : 192.168.20.50
RemotePort       : 443
TcpTestSucceeded : False
```

A failed TCP test indicates that the connection could not be established. It does not independently identify whether the cause is a firewall, routing failure, unavailable service, or other network problem.

Test the expected protocol and destination port rather than relying only on ping.

# 🗁 Step 5: Identify the Firewall Layer

A connection can be blocked at multiple points.

| Firewall Layer | Example |
|---|---|
| Client firewall | Windows Defender Firewall or Linux nftables |
| Server firewall | Host-based inbound filtering |
| Network firewall | Router or dedicated firewall appliance |
| Cloud firewall | Security group or virtual network firewall |
| Application firewall | Web Application Firewall or application access policy |
| Endpoint security | Antivirus, EDR, or device security policy |

Identify every firewall that the traffic crosses.

A useful traffic path is:

```text
Client
  |
  v
Client Firewall
  |
  v
Network Gateway Firewall
  |
  v
Server Network
  |
  v
Server Firewall
  |
  v
Application
```

A packet may be permitted by one firewall and blocked by another.

# 🗁 Step 6: Check Linux Firewall Rules

Linux systems may use nftables, iptables, firewalld, or UFW.

Identify the active firewall management system before changing rules.

### 🖆 Check UFW

Display firewall status:

```bash
sudo ufw status verbose
```

Display numbered rules:

```bash
sudo ufw status numbered
```

Check whether a port is allowed:

```bash
sudo ufw status | grep 443
```

Allow HTTPS:

```bash
sudo ufw allow 443/tcp
```

Allow SSH:

```bash
sudo ufw allow 22/tcp
```

Allow traffic from a specific subnet to a specific port:

```bash
sudo ufw allow from 192.168.10.0/24 to any port 443 proto tcp
```

Remove a rule using its number:

```bash
sudo ufw status numbered
sudo ufw delete 3
```

Use the actual rule number shown by the system.

### 🖆 Check nftables

Display the complete ruleset:

```bash
sudo nft list ruleset
```

Inspect a specific table:

```bash
sudo nft list table inet filter
```

Inspect counters and rule handles:

```bash
sudo nft -a list ruleset
```

Counters can help determine whether traffic matches a particular rule.

### 🖆 Check iptables

Display filter rules:

```bash
sudo iptables -L -n -v
```

Display rules with line numbers:

```bash
sudo iptables -L -n -v --line-numbers
```

Display NAT rules:

```bash
sudo iptables -t nat -L -n -v
```

Check the default policies:

```bash
sudo iptables -S
```

A default `DROP` or `REJECT` policy means unmatched traffic may be blocked.

Do not assume that iptables commands show the complete active policy on systems managed by nftables or another firewall service.

### 🖆 Check firewalld

Display active zones:

```bash
sudo firewall-cmd --get-active-zones
```

Display the default zone:

```bash
sudo firewall-cmd --get-default-zone
```

List rules in the active zone:

```bash
sudo firewall-cmd --list-all
```

Allow HTTPS permanently:

```bash
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

Allow a specific TCP port:

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

Verify the change:

```bash
sudo firewall-cmd --list-all
```

# 🗁 Step 7: Check Windows Defender Firewall

Windows Defender Firewall can block inbound and outbound connections based on profiles, rules, applications, ports, and network location.

Open the graphical interface:

```text
Windows Security
  -> Firewall & network protection
  -> Advanced settings
```

Alternatively, run:

```powershell
wf.msc
```

Inspect active firewall profiles:

```powershell
Get-NetFirewallProfile
```

Display enabled firewall rules:

```powershell
Get-NetFirewallRule -Enabled True
```

Inspect inbound rules:

```powershell
Get-NetFirewallRule -Direction Inbound -Enabled True
```

Inspect outbound rules:

```powershell
Get-NetFirewallRule -Direction Outbound -Enabled True
```

Inspect rules associated with a specific port:

```powershell
Get-NetFirewallPortFilter |
    Where-Object { $_.LocalPort -eq '443' }
```

Display rule names and actions:

```powershell
Get-NetFirewallRule -Enabled True |
    Select-Object DisplayName, Direction, Action, Profile
```

### 🖆 Create an Inbound Allow Rule

Allow HTTPS traffic on TCP port 443:

```powershell
New-NetFirewallRule `
    -DisplayName "Allow HTTPS Inbound" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 443 `
    -Action Allow `
    -Profile Domain,Private
```

The profile selection should match the server's actual network profile and security requirements.

Verify the rule:

```powershell
Get-NetFirewallRule -DisplayName "Allow HTTPS Inbound"
```

### 🖆 Remove an Incorrect Rule

```powershell
Remove-NetFirewallRule -DisplayName "Allow HTTPS Inbound"
```

Only remove the specific rule after confirming that it is no longer required.

# 🗁 Step 8: Inspect Firewall Rule Order and Precedence

Firewall rules are not always evaluated as a simple list where the most recently created rule wins.

Behavior depends on the platform.

Examples:

* nftables evaluates rules according to chain order and control flow.
* iptables evaluates matching rules in chain order.
* Windows Defender Firewall combines profile settings, explicit rules, and policy precedence.
* Network firewalls may use first-match or other vendor-specific processing models.

Inspect:

* Earlier deny rules.
* Default policies.
* Interface-specific rules.
* Source and destination address conditions.
* Rule direction.
* Security zones.
* Connection-state conditions.
* Centralized policy overrides.

For Linux iptables:

```bash
sudo iptables -L -n -v --line-numbers
```

For nftables:

```bash
sudo nft -a list ruleset
```

For Windows:

```powershell
Get-NetFirewallProfile
Get-NetFirewallRule -Enabled True |
    Select-Object DisplayName, Direction, Action, Profile
```

Identify the rule that actually matches the affected traffic before modifying the policy.

# 🗁 Step 9: Check Firewall Logs

Firewall logs can reveal whether packets are being dropped or rejected.

### 🖆 Linux UFW Logs

```bash
sudo journalctl -k | grep UFW
```

Depending on the system configuration:

```bash
sudo grep UFW /var/log/ufw.log
```

### 🖆 Linux Kernel Logs

```bash
sudo journalctl -k
```

Search for firewall-related messages:

```bash
sudo journalctl -k | grep -Ei 'drop|reject|denied|firewall'
```

### 🖆 Windows Firewall Logging

Enable logging through:

```text
Windows Defender Firewall with Advanced Security
  -> Windows Defender Firewall Properties
  -> Select the active profile
  -> Logging -> Customize
```

Configure dropped-packet logging as required.

The default log location is commonly:

```text
%systemroot%\system32\LogFiles\Firewall\pfirewall.log
```

Read recent entries:

```powershell
Get-Content "$env:SystemRoot\System32\LogFiles\Firewall\pfirewall.log" -Tail 50
```

Firewall logs may contain sensitive network metadata. Protect access and avoid enabling excessive logging indefinitely.

# 🗁 Step 10: Capture Packets to Identify the Blocking Point

Packet capture helps determine whether traffic reaches the host and whether responses leave it.

Linux:

```bash
sudo tcpdump -ni any host 192.168.20.50
```

Capture a specific TCP port:

```bash
sudo tcpdump -ni any 'host 192.168.20.50 and tcp port 443'
```

Capture traffic on a specific interface:

```bash
sudo tcpdump -ni eth0 'tcp port 443'
```

For a TCP connection attempt, observe:

* SYN: Client attempts to establish a connection.
* SYN-ACK: Server responds to the connection attempt.
* RST: A device rejects or resets the connection.
* Retransmitted SYN: The client receives no response to its connection attempt.
* ICMP errors: A network device may report that traffic is administratively prohibited or unreachable.

Interpret packet captures alongside firewall logs and interface-level observations. A missing packet at one capture point does not prove that a particular firewall dropped it; the packet may have been blocked earlier in the path.

# 🗁 Step 11: Verify Stateful Firewall Behavior

Most modern firewalls track connection state.

Common states include:

| State | Meaning |
|---|---|
| NEW | A connection is being initiated |
| ESTABLISHED | Traffic belongs to an established connection |
| RELATED | Traffic is associated with an existing connection |
| INVALID | Traffic does not match a valid connection-tracking state |

For Linux iptables, inspect connection-state rules:

```bash
sudo iptables -L -n -v
```

A common stateful rule pattern is:

```bash
-m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

For nftables, inspect the ruleset for connection-tracking expressions such as:

```text
ct state established,related accept
```

Investigate:

* Missing established-connection rules.
* Incorrect state matching.
* Connection tracking table exhaustion.
* Asymmetric routing.
* Unexpected NAT behavior.
* Stale connection-tracking entries.

Do not add broad stateful allow rules without understanding the firewall's existing policy and chain structure.

# 🗁 Step 12: Investigate Asymmetric Routing

Asymmetric routing occurs when traffic follows different paths in the forward and return directions.

Example:

```text
Forward path:

Client -> Firewall A -> Server

Return path:

Server -> Firewall B -> Client
```

A stateful firewall may reject return traffic if it does not see the connection's initial packets or cannot validate the connection state.

Check:

* Routing tables on both directions.
* Multiple default gateways.
* ECMP or load-balancing behavior.
* VPN routing.
* Policy-based routing.
* NAT configuration.
* Firewall state synchronization in high-availability environments.

Correct the routing design or firewall state handling rather than disabling connection tracking.

# 🗁 Step 13: Check NAT and Firewall Interaction

Network Address Translation changes source or destination IP addresses and sometimes ports.

A firewall rule may match the original address or the translated address depending on the platform and packet-processing stage.

Inspect:

* Source NAT rules.
* Destination NAT rules.
* Port-forwarding configuration.
* Firewall rule order.
* NAT rule counters.
* Interface direction.
* Return traffic.
* Connection tracking.

For Linux:

```bash
sudo iptables -t nat -L -n -v
```

For nftables:

```bash
sudo nft list ruleset
```

For a port-forwarding service, verify that:

1. The external destination address and port are correct.
2. The NAT rule translates traffic to the intended internal server.
3. The firewall permits the forwarded traffic.
4. The server listens on the translated destination port.
5. The return path is valid.

# 🗁 Step 14: Check Cloud Firewall Policies

Cloud-hosted systems may have several independent network security controls.

Examples include:

* AWS Security Groups and Network ACLs.
* Azure Network Security Groups and Azure Firewall.
* Google Cloud VPC firewall rules.
* Kubernetes NetworkPolicies.
* Cloud-native web application firewalls.

Check:

* Source and destination CIDRs.
* Ingress and egress rules.
* Protocol and port definitions.
* Rule priority.
* Network interface or subnet association.
* Service account or identity conditions where applicable.
* Route tables and network connectivity.
* Stateful versus stateless policy behavior.

For stateless network ACLs, return traffic may require explicit rules. For stateful security groups, return traffic for permitted connections is generally handled automatically.

Do not assume that a cloud virtual machine's operating-system firewall is the only security control.

# 🗁 Step 15: Check Application and Endpoint Security

Endpoint protection and application-level security can block traffic independently of the operating-system firewall.

Investigate:

* Antivirus network protection.
* Endpoint Detection and Response policies.
* Application control.
* Host intrusion prevention.
* Web Application Firewall rules.
* Application allowlists.
* Service-specific access controls.
* TLS inspection or proxy security policies.

Check security-event logs and endpoint management policies.

If a security product blocks an application, identify the relevant event and policy rather than disabling endpoint protection globally.

# 🗁 Common Diagnostic Scenarios

| Observation | Possible Explanation |
|---|---|
| Localhost works, remote access fails | Host firewall, binding address, or network firewall |
| Ping works, TCP port fails | Port-specific filtering or service issue |
| Connection times out | Silent drop, routing issue, or unavailable destination |
| Connection is immediately refused | No listener or active rejection |
| One subnet works, another fails | Source-based firewall policy or routing |
| Outbound traffic works, inbound fails | Missing inbound allow rule, NAT, or upstream filtering |
| TCP handshake succeeds, application fails | Application policy, TLS, authentication, or higher-layer issue |
| Traffic reaches server but no reply leaves | Host firewall, service, or local routing |
| Return traffic is rejected | Asymmetric path or state-tracking issue |

# 🗁 Example: Allowing an HTTPS Service on Linux

Assume a Linux server hosts an HTTPS application.

```text
Server IP:       192.168.20.50
Application Port: 443
Protocol:        TCP
Client Network:  192.168.10.0/24
Firewall:        UFW
```

Check the current firewall policy:

```bash
sudo ufw status verbose
```

If the application should be accessible only from the client subnet, add a scoped rule:

```bash
sudo ufw allow from 192.168.10.0/24 to 192.168.20.50 port 443 proto tcp
```

Verify:

```bash
sudo ufw status numbered
```

Test from an authorized client:

```bash
nc -vz 192.168.20.50 443
```

Then test the actual application:

```bash
curl -I https://192.168.20.50
```

Confirm that the application certificate, virtual host, and TLS configuration are correct. A successful TCP connection does not guarantee a successful HTTPS request.

# 🗁 Example: Allowing an Application Through Windows Firewall

Assume a Windows server hosts an internal application on TCP port 8080.

First verify that the service is listening:

```powershell
Get-NetTCPConnection -LocalPort 8080 -State Listen
```

Create a rule for the trusted client subnet:

```powershell
New-NetFirewallRule `
    -DisplayName "Internal Application TCP 8080" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 8080 `
    -RemoteAddress 192.168.10.0/24 `
    -Action Allow `
    -Profile Domain,Private
```

Inspect the rule:

```powershell
Get-NetFirewallRule -DisplayName "Internal Application TCP 8080"
```

Test from a client:

```powershell
Test-NetConnection 192.168.20.50 -Port 8080
```

If the connection still fails, inspect the active network profile, higher-level policies, service binding, and upstream firewall rules.

# 🗁 Example: Diagnosing an Incorrect Rule

Suppose an application should accept HTTPS connections from `192.168.10.0/24`, but the firewall rule permits only `192.168.11.0/24`.

The server is running, the port is correct, and the client can reach the gateway. However, traffic from the actual client subnet does not match the allow rule.

Correct the source network in the relevant policy:

```text
Expected source: 192.168.10.0/24
Configured source: 192.168.11.0/24
```

Update only the affected rule, verify its priority, and retest the application.

Avoid creating a broad rule for all source addresses to compensate for an incorrect subnet definition.

# 🗁 Common Mistakes to Avoid

* Disabling the entire firewall to test a single port.
* Allowing all inbound or outbound traffic unnecessarily.
* Opening a port without confirming the application uses it.
* Creating duplicate or conflicting firewall rules.
* Ignoring rule order and default policies.
* Forgetting the server's host firewall.
* Checking only inbound rules when outbound traffic is restricted.
* Assuming ping success proves that application traffic is allowed.
* Ignoring return traffic and stateful inspection.
* Changing NAT rules without checking firewall processing order.
* Making temporary changes without documenting them.
* Leaving diagnostic logging enabled at excessive levels.
* Forgetting to test the actual application after a port test succeeds.

# 🗁 Verify the Fix

After correcting a firewall policy:

1. Confirm the application is running and listening.
2. Verify the source, destination, protocol, and port.
3. Confirm that the intended firewall rule is active.
4. Check the rule's direction, interface, profile, and priority.
5. Review firewall logs and counters.
6. Test connectivity from the authorized source network.
7. Confirm that return traffic is permitted.
8. Test the actual application, not only the TCP port.
9. Verify that unrelated traffic remains blocked as intended.
10. Monitor the system for repeated drops or unexpected security events.

# 🗁 Prevention and Best Practices

* Follow least-privilege firewall design.
* Permit only required source networks, destination addresses, protocols, and ports.
* Document the purpose and owner of every important rule.
* Use consistent naming conventions for firewall rules.
* Review unused, duplicate, and obsolete rules regularly.
* Maintain firewall configuration backups.
* Use centralized policy management where appropriate.
* Enable useful logging for denied traffic.
* Monitor rule counters and security events.
* Test firewall changes in a controlled environment.
* Apply change management to production firewall policies.
* Separate management, application, database, and user networks.
* Use stateful inspection appropriately.
* Keep operating systems and firewall software updated.
* Review cloud security groups and network policies regularly.
* Validate both inbound and outbound traffic requirements.
* Monitor firewall capacity and connection-tracking resources.

# 🗁 Troubleshooting Checklist

* [ ] Identify the source and destination addresses.
* [ ] Confirm the destination port and protocol.
* [ ] Verify that the destination service is running.
* [ ] Confirm that the service listens on the correct interface.
* [ ] Test local application connectivity.
* [ ] Test remote port connectivity.
* [ ] Identify all firewalls along the traffic path.
* [ ] Inspect inbound and outbound rules.
* [ ] Check default policies and rule precedence.
* [ ] Verify source and destination address matching.
* [ ] Review firewall logs and rule counters.
* [ ] Inspect packet captures where necessary.
* [ ] Check connection tracking and asymmetric routing.
* [ ] Verify NAT and port-forwarding behavior.
* [ ] Inspect cloud firewall and endpoint security policies.
* [ ] Apply the minimum required policy change.
* [ ] Retest the application and return traffic.
* [ ] Document the root cause and corrective action.

# 🗁 Summary

Firewall blocking occurs when a security policy prevents required network traffic from passing. The cause may be a missing allow rule, incorrect address or port, rule precedence, host firewall, network firewall, cloud security policy, NAT interaction, or connection-tracking issue.

Effective troubleshooting requires identifying the exact traffic flow, confirming that the destination service is running, inspecting every relevant firewall layer, and using logs or packet captures to locate the blocking point.

Apply narrowly scoped corrections, preserve the intended security boundary, and verify the complete application communication path.
