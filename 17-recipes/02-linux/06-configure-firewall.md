# Configure a Linux Firewall

Learn how to configure and manage a Linux firewall using UFW (Uncomplicated Firewall). This guide covers firewall fundamentals, installing UFW, defining rules, allowing and denying traffic, enabling logging, managing application profiles, and troubleshooting connectivity.

# 🗁 Objectives

By the end of this guide, you will be able to:

* Understand Linux firewall fundamentals.
* Identify the role of Netfilter, nftables, and UFW.
* Install and configure UFW.
* Allow and deny incoming and outgoing traffic.
* Manage rules by port, protocol, IP address, and application profile.
* Enable firewall logging and inspect firewall status.
* Apply firewall rules safely on remote servers.
* Troubleshoot common firewall connectivity problems.

# 🗁 Firewall Fundamentals

A firewall controls network traffic entering or leaving a system according to a defined set of rules.

A Linux firewall typically evaluates traffic based on:

* Source IP address.
* Destination IP address.
* Source and destination ports.
* Network protocol, such as TCP or UDP.
* Network interface.
* Connection state.

# 🗁 Linux Firewall Architecture

Linux networking uses the kernel's Netfilter framework to inspect and control network packets. nftables is the modern packet-filtering interface, while iptables is its older predecessor.

UFW provides a simpler command-line interface for managing firewall rules. On many modern distributions, UFW uses the underlying Netfilter infrastructure through the system's available firewall backend.

```mermaid
flowchart TD
    A[Network Traffic] --> B[Linux Network Stack]
    B --> C[Netfilter]
    C --> D[nftables or iptables Backend]
    D --> E[Firewall Rules]
    E --> F{Traffic Allowed?}
    F -->|Yes| G[Accept Traffic]
    F -->|No| H[Drop or Reject Traffic]
    I[Administrator] --> J[UFW]
    J --> D
```

# 🗁 Install UFW

On Ubuntu and Debian-based distributions, install UFW using APT.

```bash
sudo apt update
sudo apt install ufw
```

Verify the installation:

```bash
ufw version
```

Check the current firewall status:

```bash
sudo ufw status
```

For more detailed information:

```bash
sudo ufw status verbose
```

# 🗁 Configure Default Policies

A firewall should have explicit default policies.

For a typical server, a common starting configuration is:

* Deny incoming connections by default.
* Allow outgoing connections by default.
* Deny routed traffic unless explicitly required.

Set the default policies:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw default deny routed
```

These policies provide a restrictive inbound configuration while allowing the server to initiate outbound connections.

# 🗁 Allow SSH Before Enabling the Firewall

If you manage a remote Linux server through SSH, allow SSH before enabling UFW.

The default SSH port is TCP 22:

```bash
sudo ufw allow 22/tcp
```

Alternatively, use the OpenSSH application profile if it is available:

```bash
sudo ufw allow OpenSSH
```

Check the rule:

```bash
sudo ufw status
```

If SSH uses a custom port, allow that port instead:

```bash
sudo ufw allow 2222/tcp
```

Replace `2222` with the actual SSH port configured on the server.

Keep the existing SSH session open while testing a second connection. This helps prevent accidental loss of remote access.

# 🗁 Enable UFW

After configuring the necessary access rules, enable the firewall:

```bash
sudo ufw enable
```

Confirm the firewall status:

```bash
sudo ufw status verbose
```

Expected output will resemble:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       Anywhere
```

The actual output depends on the rules and configuration present on the server.

# 🗁 Allow Traffic by Port

Allow a specific TCP port:

```bash
sudo ufw allow 80/tcp
```

Allow HTTPS:

```bash
sudo ufw allow 443/tcp
```

Allow a UDP port:

```bash
sudo ufw allow 53/udp
```

Allow a port without specifying the protocol:

```bash
sudo ufw allow 8080
```

When no protocol is specified, UFW generally creates rules for both TCP and UDP.

Allow a port range:

```bash
sudo ufw allow 3000:4000/tcp
```

Port ranges must specify a protocol.

# 🗁 Deny Traffic by Port

Explicitly deny incoming traffic on a port:

```bash
sudo ufw deny 3306/tcp
```

Deny a UDP port:

```bash
sudo ufw deny 123/udp
```

Use explicit deny rules when you need to block traffic that would otherwise be permitted by another applicable rule. Remember that UFW's default incoming policy may already deny unsolicited inbound connections.

# 🗁 Allow Traffic from a Specific IP Address

Allow all incoming traffic from a trusted IP address:

```bash
sudo ufw allow from 192.168.1.100
```

Allow a specific IP address to access SSH:

```bash
sudo ufw allow from 192.168.1.100 to any port 22 proto tcp
```

Allow a specific IP address to access a web application:

```bash
sudo ufw allow from 192.168.1.100 to any port 8080 proto tcp
```

Replace the example address with the trusted client's actual IP address.

# 🗁 Allow Traffic from a Network Subnet

Allow a private network to access the server:

```bash
sudo ufw allow from 192.168.1.0/24
```

Allow only SSH access from that subnet:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
```

This is useful when SSH access should be restricted to a management network.

# 🗁 Deny Traffic from an IP Address

Block all incoming traffic from a particular IP address:

```bash
sudo ufw deny from 203.0.113.50
```

Block access to a particular port from that address:

```bash
sudo ufw deny from 203.0.113.50 to any port 80 proto tcp
```

The address `203.0.113.50` is an example documentation address. Replace it with the actual address you intend to block.

# 🗁 Manage Application Profiles

UFW can use application profiles to simplify firewall configuration.

List available profiles:

```bash
sudo ufw app list
```

Display the ports and protocols associated with a profile:

```bash
sudo ufw app info OpenSSH
```

Allow an application profile:

```bash
sudo ufw allow OpenSSH
```

Allow a web server profile if available:

```bash
sudo ufw allow 'Nginx Full'
```

Application profile names depend on installed packages and their configuration files.

UFW application profiles are commonly stored in:

```text
/etc/ufw/applications.d/
```

# 🗁 Manage Firewall Rules

Display the current rules:

```bash
sudo ufw status
```

Display rules with their numbers:

```bash
sudo ufw status numbered
```

Example:

```text
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    Anywhere
[ 2] 80/tcp                     ALLOW IN    Anywhere
[ 3] 443/tcp                    ALLOW IN    Anywhere
```

Delete a rule by its number:

```bash
sudo ufw delete 2
```

Because deleting a rule changes the numbering of subsequent rules, run the numbered status command again before deleting another rule.

You can also delete a rule by specifying its original definition:

```bash
sudo ufw delete allow 80/tcp
```

# 🗁 Enable and Configure Firewall Logging

Enable firewall logging:

```bash
sudo ufw logging on
```

Set the logging level:

```bash
sudo ufw logging low
```

Available levels include:

* `off`: Disable firewall logging.
* `low`: Log blocked packets that do not match the default policy.
* `medium`: Include additional allowed and invalid packet information.
* `high`: Provide more detailed logging.
* `full`: Generate very detailed logs.

Higher logging levels can produce substantial log volume. Use them selectively.

Inspect firewall-related kernel messages:

```bash
sudo journalctl -k | grep -i ufw
```

On systems that use the traditional UFW log file:

```bash
sudo tail -f /var/log/ufw.log
```

The log file may not exist or may be managed differently depending on the system's logging configuration.

# 🗁 Disable UFW Temporarily

Disable the firewall:

```bash
sudo ufw disable
```

Check its status:

```bash
sudo ufw status
```

Disabling UFW stops its managed firewall rules from being enforced. Use this only when necessary for controlled troubleshooting.

# 🗁 Reset UFW Configuration

Reset UFW to its initial state:

```bash
sudo ufw reset
```

This removes existing UFW rules and disables the firewall.

After resetting, configure the default policies and required access rules again before enabling it.

# 🗁 Configure a Web Server Firewall

Consider a Linux server hosting an application through Nginx.

A typical public web server needs:

| Service | Protocol | Port | Purpose |
|---|---|---:|---|
| SSH | TCP | 22 | Remote administration |
| HTTP | TCP | 80 | Web traffic |
| HTTPS | TCP | 443 | Encrypted web traffic |

Configure the rules:

```bash
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Set the default policies:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Enable UFW:

```bash
sudo ufw enable
```

Verify:

```bash
sudo ufw status verbose
```

For a production server, consider restricting SSH to a trusted management IP or network rather than exposing it to every source address.

# 🗁 Configure a Firewall for a Development Server

Suppose a Node.js application listens on port `3000`.

Allow access from a specific development subnet:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 3000 proto tcp
```

If the application must be accessible from all IPv4 and IPv6 sources:

```bash
sudo ufw allow 3000/tcp
```

For local-only development, bind the application to `127.0.0.1` instead of exposing it on a public network interface. A firewall rule is not a substitute for choosing the correct application bind address.

# 🗁 Understand Rule Evaluation

UFW applies rules according to its rule-processing behavior and the underlying firewall backend. More specific rules and rule ordering can affect which policy applies to a packet.

Do not assume that adding a deny rule always overrides every existing allow rule. Inspect the active rules and their ordering when troubleshooting unexpected access.

For complex policies, review the generated firewall configuration and the relevant UFW documentation for the installed version.

# 🗁 Troubleshoot Firewall Problems

**SSH connection fails after enabling UFW**

Check the firewall rules:

```bash
sudo ufw status numbered
```

Verify that the actual SSH port is allowed:

```bash
sudo ufw allow 22/tcp
```

If SSH uses a custom port, allow that port instead.

**Web application is unreachable**

Check whether the application is listening:

```bash
sudo ss -tulpen
```

Check the firewall:

```bash
sudo ufw status verbose
```

Allow the required port if appropriate:

```bash
sudo ufw allow 8080/tcp
```

Also verify that the application is listening on the expected network interface.

**A firewall rule does not work as expected**

Inspect numbered rules:

```bash
sudo ufw status numbered
```

Check the application profile:

```bash
sudo ufw app list
sudo ufw app info OpenSSH
```

Review firewall logs:

```bash
sudo journalctl -k | grep -i ufw
```

**The server remains unreachable after disabling UFW**

Check other possible causes:

* Cloud provider security groups or network ACLs.
* Router or upstream firewall rules.
* Incorrect IP address or routing configuration.
* Application service failures.
* Other firewall managers or manually configured Netfilter rules.

UFW is only one layer of network access control.

# 🗁 Security Best Practices

* Use a default-deny incoming policy on servers.
* Allow only the ports required by installed services.
* Restrict SSH access to trusted IP addresses or management networks where practical.
* Confirm the SSH port is allowed before enabling UFW remotely.
* Keep an existing remote session open while testing a new connection.
* Avoid exposing database ports directly to public networks.
* Use application profiles where they accurately describe the required service.
* Review firewall rules periodically.
* Enable logging at an appropriate level.
* Monitor firewall logs for unexpected traffic.
* Coordinate host firewall rules with cloud security groups and network firewalls.
* Avoid running multiple firewall managers that modify the same ruleset without understanding their interaction.
* Document why each non-default rule exists.

# 🗁 Useful UFW Command Reference

| Command | Description |
|---|---|
| `sudo ufw status` | Display firewall status |
| `sudo ufw status verbose` | Display detailed firewall status |
| `sudo ufw status numbered` | Display numbered rules |
| `sudo ufw enable` | Enable the firewall |
| `sudo ufw disable` | Disable the firewall |
| `sudo ufw reload` | Reload firewall rules |
| `sudo ufw reset` | Reset UFW configuration |
| `sudo ufw allow 80/tcp` | Allow TCP port 80 |
| `sudo ufw deny 3306/tcp` | Deny TCP port 3306 |
| `sudo ufw delete 2` | Delete rule number 2 |
| `sudo ufw app list` | List application profiles |
| `sudo ufw app info OpenSSH` | Inspect an application profile |
| `sudo ufw logging on` | Enable firewall logging |
| `sudo ufw logging off` | Disable firewall logging |

# 🗁 Final Checklist

Before considering the firewall configuration complete, verify the following:

* [ ] UFW is installed.
* [ ] Default incoming and outgoing policies are configured.
* [ ] SSH access is explicitly allowed when remote administration is required.
* [ ] Required application ports are allowed.
* [ ] Unnecessary inbound ports are not exposed.
* [ ] Rules are restricted to trusted IP addresses or subnets where appropriate.
* [ ] Firewall logging is configured appropriately.
* [ ] The firewall is enabled.
* [ ] Required services are reachable from their intended clients.
* [ ] Remote access has been tested using a separate connection.
* [ ] Firewall rules are documented.

# 🗁 Summary

UFW simplifies Linux firewall management by providing a readable interface for configuring network access policies. By setting restrictive defaults, allowing only necessary services, limiting administrative access, and reviewing firewall logs, administrators can establish a practical host-level security boundary.

The firewall should be managed as part of a broader security strategy that also includes application security, system updates, network segmentation, and infrastructure-level access controls.
