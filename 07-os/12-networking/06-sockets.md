# Network Sockets

A network socket is a communication endpoint that allows an application to send and receive data over a network.

Sockets provide an interface between application processes and the operating system's networking stack.

Applications use sockets to communicate locally or across networks using protocols such as TCP and UDP.

For example, a web browser uses network sockets to communicate with web servers.

# 🗁 What Is a Socket?

A socket represents one endpoint of a communication channel.

A network socket is commonly identified by:

* IP address
* Transport-layer protocol
* Port number

For example:

```text
IP Address: 192.168.1.100
Port:       8080
Protocol:   TCP
```

The combination identifies a TCP endpoint on a particular host.

A socket is not simply a port. It is an operating-system-managed communication endpoint associated with an application and transport protocol.

# 🗁 Socket Communication

Applications use sockets to exchange data.

A typical client-server communication process:

```mermaid
flowchart TD
    A["Client Application"] --> B["Client Socket"]
    B --> C["Network Stack"]
    C --> D["Network"]
    D --> E["Server Network Stack"]
    E --> F["Server Socket"]
    F --> G["Server Application"]
```

The operating system handles networking operations such as:

* Protocol processing.
* Packet transmission and reception.
* Port management.
* Connection state.
* Buffer management.
* Network error reporting.

Applications interact with these facilities through socket APIs.

# 🗁 Socket Address

A socket address contains the information required to identify a communication endpoint.

For IPv4, a socket address commonly includes:

| Field | Description |
|---|---|
| Address family | Identifies the address type, such as IPv4 |
| IP address | Identifies the host or network interface |
| Port | Identifies the application endpoint |

For IPv6, the socket address also includes fields such as a flow information value and a scope identifier.

Common address families include:

* `AF_INET`: IPv4.
* `AF_INET6`: IPv6.
* `AF_UNIX`: Local inter-process communication through Unix domain sockets.

# 🗁 Socket Types

Socket types determine the communication behavior provided by the operating system.

**Stream Sockets**

Stream sockets provide a reliable, ordered byte stream.

They are commonly associated with TCP.

Characteristics:

* Connection-oriented communication.
* Reliable delivery.
* Ordered data stream.
* Retransmission of lost data.
* Flow control.
* Congestion control.

Common use cases include:

* HTTP and HTTPS.
* SSH.
* Database connections.
* Remote terminal sessions.

**Datagram Sockets**

Datagram sockets exchange independent messages called datagrams.

They are commonly associated with UDP.

Characteristics:

* Connectionless communication.
* Message boundaries are preserved.
* Delivery is not guaranteed.
* Ordering is not guaranteed.
* Lower protocol overhead than TCP in many scenarios.

Common use cases include:

* DNS queries.
* Real-time communication.
* Online gaming.
* Streaming and telemetry protocols.

**Raw Sockets**

Raw sockets provide access to lower-level network protocols and packet information.

They are used for specialized networking tasks such as:

* Network diagnostics.
* Packet inspection.
* Network protocol development.
* Certain network discovery tools.

Raw socket availability and permissions depend on the operating system.

# 🗁 TCP Sockets

TCP sockets provide reliable, connection-oriented communication.

Before exchanging application data, a TCP connection is established through the TCP three-way handshake.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN
    S->>C: SYN-ACK
    C->>S: ACK
    Note over C,S: TCP connection established
    C->>S: Application data
    S->>C: Application response
```

The TCP connection is maintained using sequence numbers, acknowledgments, retransmissions, and other TCP mechanisms.

Applications use TCP sockets when reliable and ordered byte-stream communication is required.

# 🗁 UDP Sockets

UDP sockets provide datagram-based communication without establishing a TCP-style connection.

A typical UDP exchange:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: UDP Datagram
    S->>C: UDP Response
```

UDP does not guarantee that a datagram will reach its destination.

Applications that require reliability over UDP must implement suitable mechanisms themselves or use a higher-level protocol that provides them.

# 🗁 Client and Server Sockets

Network applications commonly use a client-server architecture.

**Server Socket**

A server socket waits for incoming connection requests or datagrams.

A TCP server generally performs these operations:

1. Creates a socket.
2. Binds the socket to a local address and port.
3. Listens for incoming connections.
4. Accepts a client connection.
5. Exchanges data with the client.
6. Closes the connection when communication ends.

**Client Socket**

A client socket initiates communication with a server.

A TCP client generally performs these operations:

1. Creates a socket.
2. Connects to the server's address and port.
3. Sends and receives data.
4. Closes the connection.

# 🗁 TCP Server Socket Lifecycle

The following diagram shows a simplified TCP server lifecycle.

```mermaid
flowchart TD
    A["socket()"] --> B["bind()"]
    B --> C["listen()"]
    C --> D["accept()"]
    D --> E["send() / recv()"]
    E --> F["close()"]
    D --> G["Accept Another Client"]
    G --> D
```

The `accept()` operation returns a new connected socket for communication with a client.

The original listening socket remains available to accept additional connections.

# 🗁 TCP Client Socket Lifecycle

A simplified TCP client lifecycle:

```mermaid
flowchart TD
    A["socket()"] --> B["connect()"]
    B --> C["send() / recv()"]
    C --> D["close()"]
```

The `connect()` operation initiates a connection to the server.

After the connection is established, the client can exchange data through the socket.

# 🗁 Socket System Calls

Operating systems provide socket APIs that applications use to manage network communication.

Common socket operations include:

| Operation | Purpose |
|---|---|
| `socket()` | Creates a socket |
| `bind()` | Assigns a local address and port |
| `listen()` | Marks a TCP socket as passive and ready to accept connections |
| `accept()` | Accepts an incoming TCP connection |
| `connect()` | Initiates a connection to a remote endpoint |
| `send()` | Sends data |
| `recv()` | Receives data |
| `sendto()` | Sends a datagram to a specified destination |
| `recvfrom()` | Receives a datagram and identifies its sender |
| `shutdown()` | Disables part or all of socket communication |
| `close()` | Releases the socket descriptor |

The exact API details vary across operating systems and programming environments.

# 🗁 Socket Programming in C

C provides socket programming through operating-system networking APIs.

The following example demonstrates a simple TCP server on Linux.

**TCP Server**

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

int main(void) {
    int server_fd;
    int client_fd;

    struct sockaddr_in server_addr;

    char buffer[1024] = {0};

    server_fd = socket(AF_INET, SOCK_STREAM, 0);

    if (server_fd < 0) {
        perror("socket");
        return 1;
    }

    memset(&server_addr, 0, sizeof(server_addr));

    server_addr.sin_family = AF_INET;
    server_addr.sin_addr.s_addr = INADDR_ANY;
    server_addr.sin_port = htons(8080);

    if (bind(
        server_fd,
        (struct sockaddr *)&server_addr,
        sizeof(server_addr)
    ) < 0) {
        perror("bind");
        close(server_fd);
        return 1;
    }

    if (listen(server_fd, 5) < 0) {
        perror("listen");
        close(server_fd);
        return 1;
    }

    printf("Server listening on port 8080\n");

    client_fd = accept(NULL, NULL, NULL);

    if (client_fd < 0) {
        perror("accept");
        close(server_fd);
        return 1;
    }

    read(client_fd, buffer, sizeof(buffer) - 1);

    printf("Client message: %s\n", buffer);

    const char *response = "Hello from server";

    send(client_fd, response, strlen(response), 0);

    close(client_fd);
    close(server_fd);

    return 0;
}
```

Compile the program:

```bash
gcc server.c -o server
```

Run the server:

```bash
./server
```

The server listens on TCP port `8080`.

**TCP Client**

A simple client can connect to the server and exchange data.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

int main(void) {
    int sock_fd;

    struct sockaddr_in server_addr;

    char buffer[1024] = {0};

    sock_fd = socket(AF_INET, SOCK_STREAM, 0);

    if (sock_fd < 0) {
        perror("socket");
        return 1;
    }

    memset(&server_addr, 0, sizeof(server_addr));

    server_addr.sin_family = AF_INET;
    server_addr.sin_port = htons(8080);

    if (inet_pton(
        AF_INET,
        "127.0.0.1",
        &server_addr.sin_addr
    ) <= 0) {
        perror("inet_pton");
        close(sock_fd);
        return 1;
    }

    if (connect(
        sock_fd,
        (struct sockaddr *)&server_addr,
        sizeof(server_addr)
    ) < 0) {
        perror("connect");
        close(sock_fd);
        return 1;
    }

    const char *message = "Hello from client";

    send(sock_fd, message, strlen(message), 0);

    read(sock_fd, buffer, sizeof(buffer) - 1);

    printf("Server response: %s\n", buffer);

    close(sock_fd);

    return 0;
}
```

Compile the client:

```bash
gcc client.c -o client
```

Run the server first, then run the client in another terminal.

Both programs communicate through TCP sockets on the loopback interface.

# 🗁 Socket Programming in Python

Python provides socket programming through its built-in `socket` module.

**TCP Server**

```python
import socket

HOST = "127.0.0.1"
PORT = 8080

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as server:
    server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)

    server.bind((HOST, PORT))
    server.listen()

    print(f"Listening on {HOST}:{PORT}")

    conn, address = server.accept()

    with conn:
        print("Connected:", address)

        data = conn.recv(1024)

        print("Client message:", data.decode())

        conn.sendall(b"Hello from server")
```

**TCP Client**

```python
import socket

HOST = "127.0.0.1"
PORT = 8080

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as client:
    client.connect((HOST, PORT))

    client.sendall(b"Hello from client")

    response = client.recv(1024)

    print("Server response:", response.decode())
```

The server must be running before the client connects.

# 🗁 UDP Socket Programming in Python

UDP does not use the TCP `listen()` and `accept()` lifecycle.

A UDP server receives datagrams using `recvfrom()`.

**UDP Server**

```python
import socket

HOST = "127.0.0.1"
PORT = 9090

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as server:
    server.bind((HOST, PORT))

    print(f"UDP server listening on {HOST}:{PORT}")

    while True:
        data, address = server.recvfrom(1024)

        print("Message:", data.decode())
        print("Sender:", address)

        server.sendto(b"UDP response", address)
```

**UDP Client**

```python
import socket

HOST = "127.0.0.1"
PORT = 9090

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as client:
    client.sendto(b"Hello from UDP client", (HOST, PORT))

    response, address = client.recvfrom(1024)

    print("Server response:", response.decode())
```

UDP sockets preserve message boundaries, unlike TCP's byte-stream interface.

# 🗁 Socket Buffers

Sockets use buffers to temporarily hold data during communication.

Important buffer types include:

**Send Buffer**

Stores outgoing data before it is transmitted through the network stack.

**Receive Buffer**

Stores incoming data until the application reads it.

Buffers help applications and the networking stack operate asynchronously.

If an application does not read incoming data quickly enough, its receive buffer may become full.

If the send buffer cannot accept additional data, a blocking send operation may wait for available space.

# 🗁 Blocking and Non-Blocking Sockets

Socket operations can use different blocking behaviors.

**Blocking Sockets**

A blocking socket operation waits until the operation can proceed or a relevant error occurs.

For example, a blocking `recv()` call may wait until data becomes available.

**Non-Blocking Sockets**

A non-blocking socket operation returns immediately when it cannot complete at that moment.

The application must handle conditions such as temporarily unavailable data.

Non-blocking sockets are useful for applications that manage many connections concurrently.

# 🗁 I/O Multiplexing

I/O multiplexing allows an application to monitor multiple sockets and respond when they become ready for I/O operations.

Common mechanisms include:

| Mechanism | Description |
|---|---|
| `select()` | Monitors multiple file descriptors |
| `poll()` | Monitors a set of file descriptors |
| `epoll` | Linux event notification mechanism |
| `kqueue` | Event notification mechanism available on BSD-derived systems and macOS |
| `io_uring` | Linux asynchronous I/O interface |

I/O multiplexing is useful for network servers that handle many concurrent connections.

For example, a server can monitor hundreds or thousands of sockets without creating one dedicated thread for every connection.

# 🗁 Unix Domain Sockets

Unix domain sockets provide communication between processes on the same operating system.

They do not require IP addresses or network interfaces.

They are commonly used for local inter-process communication.

Example socket path:

```text
/run/service.sock
```

Common socket types include:

* `SOCK_STREAM`
* `SOCK_DGRAM`
* `SOCK_SEQPACKET`

Unix domain sockets can provide efficient local communication and support operating-system features such as filesystem permissions and credential passing.

# 🗁 Socket Ports and Connections

A port identifies an application endpoint within a transport protocol.

Common port ranges:

| Range | Name | Purpose |
|---|---|---|
| 0–1023 | System ports | Commonly used by standard services |
| 1024–49151 | User ports | Registered application services |
| 49152–65535 | Dynamic or private ports | Commonly used for temporary client endpoints |

Port allocation and usage can vary by operating system.

A TCP connection is identified by a combination of:

* Source IP address.
* Source port.
* Destination IP address.
* Destination port.
* Transport protocol.

This combination is commonly called a five-tuple.

Multiple client connections can communicate with the same server IP address and port because their source endpoints differ.

# 🗁 Listening and Established Sockets

TCP sockets can exist in different states.

Common TCP states include:

| State | Description |
|---|---|
| LISTEN | Waiting for incoming connection requests |
| SYN-SENT | Connection request has been sent |
| SYN-RECEIVED | Connection request has been received |
| ESTABLISHED | Connection is active |
| FIN-WAIT-1 | Local endpoint has started closing |
| FIN-WAIT-2 | Waiting for the remote endpoint to close |
| CLOSE-WAIT | Remote endpoint has initiated closure |
| LAST-ACK | Waiting for acknowledgment of local closure |
| TIME-WAIT | Waiting before fully releasing connection state |
| CLOSED | No active connection |

These states help the TCP implementation manage connection establishment and termination.

# 🗁 Inspect Sockets in Linux

Linux provides several commands for inspecting socket activity.

Display listening TCP and UDP sockets:

```bash
ss -lntu
```

Display all TCP sockets:

```bash
ss -at
```

Display all UDP sockets:

```bash
ss -au
```

Display processes associated with sockets:

```bash
sudo ss -lntup
```

Display established TCP connections:

```bash
ss -t state established
```

The `ss` utility is generally preferred over the older `netstat` command on modern Linux systems.

# 🗁 Inspect Socket Activity with lsof

The `lsof` utility can show network sockets associated with processes.

Display network connections:

```bash
sudo lsof -i
```

Display TCP connections:

```bash
sudo lsof -iTCP
```

Display processes using port `8080`:

```bash
sudo lsof -i :8080
```

Display listening network sockets:

```bash
sudo lsof -i -P -n
```

These commands help identify which applications are using network ports.

# 🗁 Socket Errors

Socket operations can fail for several reasons.

| Error | Possible Meaning |
|---|---|
| `ECONNREFUSED` | Connection was actively refused |
| `ETIMEDOUT` | Connection or operation timed out |
| `EADDRINUSE` | Address or port is already in use |
| `EADDRNOTAVAIL` | Requested address is unavailable |
| `EHOSTUNREACH` | Destination host is unreachable |
| `ENETUNREACH` | Destination network is unreachable |
| `EPIPE` | Attempted operation on a broken stream connection |
| `ECONNRESET` | Connection was reset by the remote endpoint |

Correct error handling is important because network conditions can change during application execution.

# 🗁 Socket Security

Network sockets expose application services through communication endpoints.

Poor socket configuration can create security vulnerabilities.

Important security practices include:

* Bind services only to required interfaces.
* Avoid exposing unnecessary listening ports.
* Validate incoming application data.
* Use encryption for sensitive communication.
* Authenticate clients where required.
* Apply firewall rules.
* Set appropriate connection and operation timeouts.
* Limit resource consumption.
* Handle malformed packets and unexpected disconnects.
* Avoid trusting client-supplied addresses or identifiers.

For sensitive application communication, TLS can provide encryption and server authentication.

# 🗁 Practical Exercises

**Exercise: Inspect Listening Sockets**

1. Run `ss -lntu`.
2. Identify TCP listening sockets.
3. Identify UDP sockets.
4. Record the associated local addresses and ports.
5. Compare the output before and after starting a local server.

**Exercise: Build a TCP Client and Server**

1. Create the Python TCP server.
2. Start the server.
3. Create the Python TCP client.
4. Connect the client to the server.
5. Send a message.
6. Receive the response.
7. Inspect the connection using `ss`.

**Exercise: Build a UDP Client and Server**

1. Create the UDP server.
2. Bind it to port `9090`.
3. Create the UDP client.
4. Send a datagram.
5. Receive the response.
6. Compare the UDP communication flow with TCP.

**Exercise: Identify a Port Owner**

Start a local service on port `8080`.

Run:

```bash
sudo lsof -i :8080
```

Identify the process and its process ID.

Stop the service and inspect the port again.

**Exercise: Inspect TCP Connection States**

1. Start a TCP server.
2. Connect a client.
3. Run `ss -at`.
4. Identify the established connection.
5. Close the client.
6. Observe the connection state changes.

# 🗁 Key Takeaways

* A socket is a communication endpoint managed by the operating system.
* Network sockets commonly use IP addresses, transport protocols, and port numbers.
* TCP stream sockets provide reliable, ordered byte-stream communication.
* UDP datagram sockets exchange independent messages without guaranteed delivery.
* Server sockets bind to local addresses and accept or receive incoming communication.
* Client sockets initiate communication with remote endpoints.
* Socket APIs provide operations such as `socket()`, `bind()`, `listen()`, `accept()`, and `connect()`.
* Blocking and non-blocking sockets provide different I/O behaviors.
* I/O multiplexing allows applications to manage multiple sockets efficiently.
* Unix domain sockets support local inter-process communication.
* Linux provides `ss` and `lsof` for inspecting socket activity.
* Socket security requires careful interface binding, authentication, encryption, and resource management.
