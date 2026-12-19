# NETSTAT

`netstat` (Network Statistics) is a Windows command-line utility used to display active network connections, listening ports, routing information, and network protocol statistics.

It is commonly used for network troubleshooting, security investigations, and monitoring application communication.

# 🗁 Basic Syntax

```cmd
netstat
```

Displays active TCP connections.

The output typically includes:

* Protocol.
* Local address.
* Foreign address.
* Connection state.

Example:

```text
Proto  Local Address          Foreign Address        State
TCP    192.168.1.100:52145    142.250.190.14:443     ESTABLISHED
TCP    192.168.1.100:52146    192.168.1.1:80         TIME_WAIT
```

# 🗁 Display All Connections and Listening Ports

```cmd
netstat -a
```

Displays active connections and listening ports for TCP and UDP.

Listening ports represent services or applications waiting for incoming network communication.

# 🗁 Display TCP Connections

```cmd
netstat -t
```

Displays TCP connections.

# 🗁 Display UDP Endpoints

```cmd
netstat -u
```

Displays UDP endpoints.

# 🗁 Display Listening Ports

```cmd
netstat -an
```

Displays all connections and listening ports using numerical IP addresses and port numbers.

The `-n` option avoids resolving addresses and service names.

Example:

```text
Proto  Local Address          Foreign Address        State
TCP    0.0.0.0:80             0.0.0.0:0              LISTENING
TCP    0.0.0.0:443            0.0.0.0:0              LISTENING
TCP    192.168.1.100:52145    142.250.190.14:443     ESTABLISHED
UDP    0.0.0.0:53             *:*
```

# 🗁 Display Process IDs

```cmd
netstat -ano
```

Displays network connections and listening ports with their associated Process IDs (PIDs).

Important fields:

| Field | Description |
|---|---|
| Proto | Network protocol |
| Local Address | Local IP address and port |
| Foreign Address | Remote IP address and port |
| State | TCP connection state |
| PID | Process identifier |

Example:

```text
Proto  Local Address       Foreign Address      State         PID
TCP    0.0.0.0:80          0.0.0.0:0            LISTENING     1200
TCP    0.0.0.0:443         0.0.0.0:0            LISTENING     1500
TCP    192.168.1.100:5000  192.168.1.20:443     ESTABLISHED   4200
```

# 🗁 Identify a Process Using a Port

Use `netstat -ano` to identify the PID associated with a port.

Example:

```cmd
netstat -ano | findstr :8080
```

Find the process name:

```cmd
tasklist /FI "PID eq 4200"
```

Display detailed process information:

```powershell
Get-Process -Id 4200
```

This is useful when a port is already occupied and you need to identify the application using it.

# 🗁 Display Executable Names

```cmd
netstat -b
```

Displays the executable involved in creating each connection or listening port, where available.

Run the command from an elevated terminal for the most complete results.

Combine executable names with numerical addresses:

```cmd
netstat -abn
```

# 🗁 Display Network Statistics

```cmd
netstat -s
```

Displays statistics for network protocols.

Information may include:

* IPv4 statistics.
* IPv6 statistics.
* ICMP statistics.
* TCP statistics.
* UDP statistics.

Display TCP statistics:

```cmd
netstat -s -p tcp
```

Display UDP statistics:

```cmd
netstat -s -p udp
```

Display IPv4 statistics:

```cmd
netstat -s -p ipv4
```

# 🗁 Display Routing Table

```cmd
netstat -r
```

Displays the local IP routing table.

It includes:

* Network destinations.
* Netmasks.
* Gateways.
* Interfaces.
* Route metrics.

This information helps administrators understand how Windows forwards packets to different networks.

# 🗁 Continuous Monitoring

Use `-o` to display process IDs and an interval to refresh the output.

```cmd
netstat -ano 5
```

The command refreshes the connection information every five seconds until interrupted.

Stop monitoring with:

```text
Ctrl + C
```

# 🗁 Common NETSTAT Options

| Option | Description |
|---|---|
| `-a` | Displays all connections and listening ports |
| `-b` | Displays executable names |
| `-e` | Displays Ethernet statistics |
| `-n` | Displays numerical addresses and port numbers |
| `-o` | Displays process IDs |
| `-p` | Filters by protocol |
| `-r` | Displays the routing table |
| `-s` | Displays protocol statistics |
| `-f` | Displays fully qualified domain names for foreign addresses where available |
| `-q` | Displays all connections, listening ports, and bound non-listening TCP ports |
| `-?` | Displays command help |

# 🗁 Understanding TCP Connection States

`netstat` displays the current state of TCP connections.

| State | Description |
|---|---|
| LISTENING | Waiting for incoming connections |
| ESTABLISHED | Connection is active |
| SYN_SENT | Connection request has been sent |
| SYN_RECEIVED | Connection request has been received |
| FIN_WAIT_1 | Waiting for connection termination response |
| FIN_WAIT_2 | Waiting for the remote endpoint to close |
| CLOSE_WAIT | Remote endpoint has closed its connection |
| CLOSING | Both endpoints are closing simultaneously |
| LAST_ACK | Waiting for acknowledgment of a termination request |
| TIME_WAIT | Waiting before a closed connection is fully released |

UDP does not establish connections like TCP, so UDP entries do not have TCP connection states.

# 🗁 Understanding Network Addresses

A network endpoint usually contains an IP address and port number.

Example:

```text
192.168.1.100:443
```

| Component | Value |
|---|---|
| IP Address | `192.168.1.100` |
| Port | `443` |

Common service ports:

| Port | Protocol | Common Service |
|---:|---|---|
| 20 | TCP | FTP Data |
| 21 | TCP | FTP Control |
| 22 | TCP | SSH |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 143 | TCP | IMAP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB |
| 3389 | TCP/UDP | Remote Desktop |

# 🗁 Practical Troubleshooting

**Find Applications Using a Port**

```cmd
netstat -ano | findstr :3000
```

Identify the associated process:

```cmd
tasklist /FI "PID eq 4200"
```

**Check Listening Ports**

```cmd
netstat -ano | findstr LISTENING
```

**Check Active Connections**

```cmd
netstat -ano | findstr ESTABLISHED
```

**Find a Specific Remote Connection**

```cmd
netstat -ano | findstr 192.168.1.20
```

**Check Whether a Web Server Is Listening**

```cmd
netstat -ano | findstr :80
```

```cmd
netstat -ano | findstr :443
```

**Check Network Statistics**

```cmd
netstat -s
```

# 🗁 NETSTAT with PowerShell

PowerShell provides structured networking commands for connection monitoring.

Display TCP connections:

```powershell
Get-NetTCPConnection
```

Display listening TCP ports:

```powershell
Get-NetTCPConnection -State Listen
```

Display established connections:

```powershell
Get-NetTCPConnection -State Established
```

Display UDP endpoints:

```powershell
Get-NetUDPEndpoint
```

Find a process using port 8080:

```powershell
Get-NetTCPConnection -LocalPort 8080 |
    Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess
```

Identify the process:

```powershell
Get-Process -Id 4200
```

Display connections with process information:

```powershell
Get-NetTCPConnection |
    ForEach-Object {
        $process = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue

        [PSCustomObject]@{
            LocalAddress = $_.LocalAddress
            LocalPort = $_.LocalPort
            RemoteAddress = $_.RemoteAddress
            RemotePort = $_.RemotePort
            State = $_.State
            ProcessName = $process.ProcessName
            PID = $_.OwningProcess
        }
    }
```

# 🗁 NETSTAT Best Practices

* Use `netstat -ano` to investigate ports and process IDs.
* Use `netstat -abn` to identify executables associated with connections.
* Check listening ports when troubleshooting server applications.
* Investigate unexpected established connections.
* Use PowerShell networking cmdlets for structured output.
* Compare network activity with the associated process.
* Do not assume every listening port is exposed to the internet.
* Review firewall rules and network interface bindings.
* Monitor unexpected connections during security investigations.

# 🗁 Summary

`netstat` is an important Windows networking utility for inspecting active connections, listening ports, TCP states, routing information, and protocol statistics.

Commands such as `netstat -ano`, `netstat -abn`, `netstat -r`, and `netstat -s` are especially useful for system administration and network troubleshooting.
