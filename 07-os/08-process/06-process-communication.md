# Process Communication

Process communication is the mechanism through which independent processes exchange data, coordinate execution, and share information.

Operating systems provide several interprocess communication (IPC) mechanisms. Each mechanism offers different capabilities, performance characteristics, synchronization requirements, and security properties.

IPC is essential for multitasking systems, client-server applications, background services, distributed systems, and operating-system components.

# 🗁 IPC Fundamentals

### 🖆 What Is Interprocess Communication?

Interprocess Communication (IPC) refers to operating-system mechanisms that allow processes to exchange information or coordinate their activities.

Processes normally have separate virtual address spaces. IPC provides controlled ways to communicate across those boundaries.

### 🖆 Why Process Communication Matters

IPC enables applications to:

* Exchange data between processes.
* Coordinate concurrent operations.
* Share information without duplicating resources.
* Implement client-server architectures.
* Synchronize access to shared resources.
* Build modular applications.
* Communicate with operating-system services.
* Support parallel and distributed workloads.

### 🖆 IPC Architecture

```mermaid
flowchart TD
    A["Process A"] --> C["IPC Mechanism"]
    C --> B["Process B"]
    C --> D["Operating System Kernel"]
    D --> C
    A --> E["Synchronization"]
    E --> B
```

### 🖆 IPC Design Models

Two major communication models are commonly used:

| Model | Description |
|---|---|
| Shared memory | Processes access a common memory region |
| Message passing | Processes exchange messages through an operating-system mechanism |

These models can be implemented using several different IPC interfaces.

# 🗁 Shared Memory

### 🖆 What Is Shared Memory?

Shared memory allows multiple processes to access the same physical memory region through their virtual address spaces.

Instead of copying data through a communication channel, processes read and write directly to the shared region.

### 🖆 Shared Memory Architecture

```mermaid
flowchart TD
    A["Process A"] --> C["Shared Memory Region"]
    B["Process B"] --> C
    C --> D["Physical Memory"]
```

### 🖆 Shared Memory Characteristics

* High-performance data exchange.
* Suitable for large data transfers.
* Avoids repeated message copying between participating processes.
* Requires synchronization.
* Requires careful memory-access coordination.
* Requires explicit lifecycle and permission management.

### 🖆 POSIX Shared Memory

POSIX provides shared-memory interfaces such as:

* `shm_open()`.
* `ftruncate()`.
* `mmap()`.
* `munmap()`.
* `shm_unlink()`.

Example:

```c
#include <stdio.h>
#include <stdlib.h>
#include <fcntl.h>
#include <sys/mman.h>
#include <sys/stat.h>
#include <unistd.h>
#include <string.h>

int main(void) {
    const char *name = "/demo_shared_memory";
    const size_t size = 4096;

    int fd = shm_open(name, O_CREAT | O_RDWR, 0600);

    if (fd == -1) {
        perror("shm_open");
        return 1;
    }

    if (ftruncate(fd, size) == -1) {
        perror("ftruncate");
        close(fd);
        shm_unlink(name);
        return 1;
    }

    char *memory = mmap(
        NULL,
        size,
        PROT_READ | PROT_WRITE,
        MAP_SHARED,
        fd,
        0
    );

    if (memory == MAP_FAILED) {
        perror("mmap");
        close(fd);
        shm_unlink(name);
        return 1;
    }

    strcpy(memory, "Hello from shared memory");

    printf("%s\n", memory);

    munmap(memory, size);
    close(fd);
    shm_unlink(name);

    return 0;
}
```

This example creates and accesses a shared-memory object. A separate process can open the same object and access the same region.

### 🖆 Shared Memory Synchronization

Shared memory does not automatically prevent concurrent access.

Processes may need synchronization mechanisms such as:

* POSIX semaphores.
* Process-shared mutexes.
* Process-shared condition variables.
* Atomic operations.

Without synchronization, concurrent access can cause race conditions and inconsistent data.

# 🗁 Pipes

### 🖆 What Is a Pipe?

A pipe is an IPC mechanism that transfers data through a byte stream.

A traditional anonymous pipe has a read end and a write end.

Data written to the write end can be read from the read end.

### 🖆 Anonymous Pipe Architecture

```mermaid
flowchart LR
    A["Process A"] -->|"Write"| B["Pipe Buffer"]
    B -->|"Read"| C["Process B"]
```

### 🖆 Pipe Characteristics

* Commonly used between related processes.
* Usually unidirectional.
* Transfers data as a byte stream.
* Uses kernel-managed buffering.
* Supports producer-consumer communication.
* Requires correct file-descriptor management.

### 🖆 Create a Pipe in C

The `pipe()` system call creates a pipe and returns two file descriptors.

```c
#include <stdio.h>
#include <unistd.h>
#include <string.h>
#include <sys/wait.h>

int main(void) {
    int fd[2];

    if (pipe(fd) == -1) {
        perror("pipe");
        return 1;
    }

    pid_t pid = fork();

    if (pid == -1) {
        perror("fork");
        return 1;
    }

    if (pid == 0) {
        close(fd[1]);

        char buffer[100] = {0};

        ssize_t bytes = read(fd[0], buffer, sizeof(buffer) - 1);

        if (bytes > 0) {
            printf("Child received: %s\n", buffer);
        }

        close(fd[0]);
    } else {
        close(fd[0]);

        const char *message = "Hello from parent";

        write(fd[1], message, strlen(message));

        close(fd[1]);
        wait(NULL);
    }

    return 0;
}
```

The parent writes data to the pipe, and the child reads it.

### 🖆 Shell Pipes

Shells also provide pipe syntax for connecting command output to another command's input.

Example:

```bash
ps aux | grep nginx
```

Another example:

```bash
cat access.log | grep "404" | wc -l
```

A shell pipe connects the standard output of one command to the standard input of the next command.

# 🗁 Named Pipes

### 🖆 What Is a Named Pipe?

A named pipe, also called a FIFO, is a pipe represented by a filesystem entry.

Unlike an anonymous pipe, a named pipe can be accessed by unrelated processes that have permission to open it.

### 🖆 Named Pipe Characteristics

* Has a filesystem pathname.
* Supports communication between unrelated processes.
* Transfers data as a byte stream.
* Uses kernel-managed buffering.
* Supports reader and writer coordination.
* Does not store data permanently like a regular file.

### 🖆 Create a Named Pipe

```bash
mkfifo /tmp/application-pipe
```

Inspect it:

```bash
ls -l /tmp/application-pipe
```

The file type indicator should identify it as a FIFO.

### 🖆 Write to a Named Pipe

Terminal 1:

```bash
echo "Hello through FIFO" > /tmp/application-pipe
```

Terminal 2:

```bash
cat /tmp/application-pipe
```

The reader and writer coordinate through the FIFO.

### 🖆 Remove a Named Pipe

```bash
rm /tmp/application-pipe
```

# 🗁 Message Queues

### 🖆 What Is a Message Queue?

A message queue is an IPC mechanism that allows processes to exchange discrete messages.

Messages are stored in a queue until they are received or otherwise removed.

Unlike pipes, message queues preserve message boundaries.

### 🖆 Message Queue Architecture

```mermaid
flowchart LR
    A["Producer Process"] --> B["Message Queue"]
    B --> C["Consumer Process"]
```

### 🖆 Message Queue Characteristics

* Transfers discrete messages.
* Preserves message boundaries.
* Can support message priorities.
* Allows asynchronous communication.
* Uses kernel-managed message storage.
* Requires queue lifecycle management.

### 🖆 POSIX Message Queues

POSIX provides message queue functions such as:

* `mq_open()`.
* `mq_send()`.
* `mq_receive()`.
* `mq_getattr()`.
* `mq_close()`.
* `mq_unlink()`.

Example:

```c
#include <stdio.h>
#include <fcntl.h>
#include <mqueue.h>
#include <string.h>
#include <sys/stat.h>

int main(void) {
    const char *name = "/demo_queue";

    struct mq_attr attributes = {
        .mq_flags = 0,
        .mq_maxmsg = 10,
        .mq_msgsize = 256,
        .mq_curmsgs = 0
    };

    mqd_t queue = mq_open(
        name,
        O_CREAT | O_RDWR,
        0600,
        &attributes
    );

    if (queue == (mqd_t)-1) {
        perror("mq_open");
        return 1;
    }

    const char *message = "Hello from message queue";

    if (mq_send(queue, message, strlen(message) + 1, 0) == -1) {
        perror("mq_send");
        mq_close(queue);
        mq_unlink(name);
        return 1;
    }

    char buffer[256];
    unsigned int priority;

    ssize_t bytes = mq_receive(
        queue,
        buffer,
        sizeof(buffer),
        &priority
    );

    if (bytes >= 0) {
        printf("Received: %s\n", buffer);
    } else {
        perror("mq_receive");
    }

    mq_close(queue);
    mq_unlink(name);

    return 0;
}
```

This example sends and receives a message through a POSIX message queue.

# 🗁 Sockets

### 🖆 What Is a Socket?

A socket is a communication endpoint used by processes to exchange data.

Sockets support communication between processes on the same machine or across a network.

### 🖆 Socket Characteristics

* Supports local process communication.
* Supports network communication.
* Supports different communication protocols.
* Can provide stream or datagram semantics.
* Supports client-server architectures.
* Can communicate between different operating systems.

### 🖆 Socket Types

| Socket Type | Description | Common Protocol |
|---|---|---|
| Stream | Reliable, ordered byte stream | TCP |
| Datagram | Message-oriented communication | UDP |
| Raw | Access to lower-level protocol interfaces | Protocol-dependent |
| Unix domain | Local interprocess communication | Unix domain sockets |

### 🖆 TCP Socket Communication

A typical TCP client-server workflow:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Connect
    S-->>C: Accept Connection
    C->>S: Send Data
    S-->>C: Response
    C->>S: Close Connection
    S-->>C: Connection Closed
```

### 🖆 Unix Domain Sockets

Unix domain sockets provide local IPC using a filesystem pathname or an abstract namespace on supported systems.

Example:

```bash
ss -xl
```

This lists Unix domain sockets on Linux.

Unix domain sockets are commonly used by local services, databases, container runtimes, and system-management tools.

# 🗁 Signals as Process Communication

### 🖆 Signal-Based Notification

Signals allow one process to notify another process about an event.

Example:

```bash
kill -USR1 1234
```

This sends `SIGUSR1` to process ID `1234`.

Applications can register handlers for user-defined signals such as:

* `SIGUSR1`.
* `SIGUSR2`.

### 🖆 Signal Characteristics

* Lightweight event notification.
* Limited data-carrying capability.
* Asynchronous delivery.
* Useful for control events.
* Requires careful signal-handler design.

Signals are suitable for notification rather than general-purpose data exchange.

# 🗁 Semaphores

### 🖆 What Is a Semaphore?

A semaphore is a synchronization primitive used to coordinate access to shared resources.

It maintains a counter that can be modified through atomic operations.

Semaphores are commonly used to coordinate processes and threads.

### 🖆 Semaphore Types

| Type | Description |
|---|---|
| Binary semaphore | Uses two logical states to coordinate access |
| Counting semaphore | Maintains a counter representing available resources |

A binary semaphore can provide mutual-exclusion-like coordination, although a mutex is usually preferable when ownership semantics are required.

### 🖆 Semaphore Operations

Common semaphore operations include:

* Wait or decrement.
* Post or increment.
* Initialization.
* Destruction or removal.

### 🖆 POSIX Semaphore Interfaces

POSIX provides:

* `sem_init()`.
* `sem_wait()`.
* `sem_trywait()`.
* `sem_post()`.
* `sem_destroy()`.
* `sem_open()`.
* `sem_close()`.
* `sem_unlink()`.

Semaphores coordinate access but do not themselves transfer application data.

# 🗁 File-Based Communication

### 🖆 Communication Through Files

Processes can exchange information by reading and writing shared files.

This approach is useful when data must remain available after the producing process exits.

### 🖆 File-Based IPC Characteristics

* Uses ordinary filesystem operations.
* Supports persistent data exchange.
* Can be inspected with standard tools.
* May require file locking.
* Can introduce filesystem I/O overhead.
* Requires lifecycle and permission management.

### 🖆 File Locking

File locking coordinates access to files shared by multiple processes.

On Unix-like systems, common interfaces include:

* `flock()`.
* `fcntl()` record locking.
* `lockf()`.

Example:

```bash
flock /tmp/application.lock -c 'echo "Exclusive operation"'
```

File locking is useful when multiple processes must avoid conflicting updates.

# 🗁 IPC Synchronization

### 🖆 Why Synchronization Is Required

Concurrent processes may access shared resources at the same time.

Without proper coordination, they can produce:

* Race conditions.
* Lost updates.
* Inconsistent data.
* Resource corruption.
* Deadlocks.

### 🖆 Common Synchronization Mechanisms

| Mechanism | Purpose |
|---|---|
| Mutex | Provides mutual exclusion |
| Semaphore | Coordinates resource availability |
| Condition variable | Allows waiting for a condition |
| File lock | Coordinates file access |
| Atomic operation | Provides indivisible updates |
| Read-write lock | Coordinates readers and writers |

### 🖆 Race Condition Example

Suppose two processes increment the same shared counter.

A simple increment may involve multiple operations:

1. Read the current counter.
2. Add one.
3. Write the updated counter.

If both processes perform these steps concurrently, one update may overwrite the other.

Synchronization or atomic operations are required to protect the shared state.

### 🖆 Deadlock in IPC

A deadlock occurs when processes wait indefinitely for resources held by one another.

Typical deadlock conditions include:

* Mutual exclusion.
* Hold and wait.
* No preemption.
* Circular wait.

Good synchronization design should minimize lock dependencies and use consistent resource-acquisition ordering.

# 🗁 IPC Comparison

### 🖆 Communication Mechanism Comparison

| Mechanism | Data Model | Local | Network | Common Use |
|---|---|---|---|---|
| Shared memory | Shared data region | Yes | No, not directly | High-performance data exchange |
| Anonymous pipe | Byte stream | Yes | No | Related-process communication |
| Named pipe | Byte stream | Yes | No | Local unrelated-process communication |
| Message queue | Discrete messages | Yes | No | Asynchronous message exchange |
| Unix domain socket | Stream or datagram | Yes | No | Local client-server communication |
| Network socket | Stream or datagram | Yes | Yes | Network communication |
| Signals | Event notification | Yes | No, not directly | Process control |
| Semaphore | Synchronization state | Yes | No, not directly | Resource coordination |
| Files | Persistent data | Yes | Through network filesystems | Persistent exchange |

### 🖆 Choosing an IPC Mechanism

Consider these factors when selecting an IPC mechanism:

* Data volume.
* Communication latency.
* Message boundaries.
* Synchronization requirements.
* Process relationships.
* Local or network communication.
* Persistence requirements.
* Security and access control.
* Portability.
* Operational complexity.

# 🗁 IPC Security

### 🖆 Access Control

IPC resources should be protected against unauthorized access.

Important controls include:

* File permissions.
* User and group ownership.
* Socket permissions.
* Shared-memory permissions.
* Message-queue permissions.
* Process identity verification.

### 🖆 Input Validation

Processes should validate received data before using it.

Validation should cover:

* Message length.
* Data format.
* Expected message type.
* Buffer boundaries.
* Sender identity where applicable.
* Authorization requirements.

### 🖆 Resource Management

IPC resources should be cleaned up correctly.

Examples include:

* Closing file descriptors.
* Closing sockets.
* Unmapping shared memory.
* Removing named pipes when no longer needed.
* Closing and unlinking message queues.
* Releasing locks and semaphores.

# 🗁 IPC in Linux

### 🖆 Inspect System IPC Resources

Linux provides the `ipcs` command for inspecting System V IPC objects.

```bash
ipcs
```

Inspect shared-memory segments:

```bash
ipcs -m
```

Inspect message queues:

```bash
ipcs -q
```

Inspect semaphore arrays:

```bash
ipcs -s
```

### 🖆 Inspect IPC-Related Filesystems

```bash
mount | grep -E 'tmpfs|mqueue'
```

Common IPC-related filesystem locations include:

* `/dev/shm/` for POSIX shared-memory objects.
* `/dev/mqueue/` for mounted POSIX message queues.
* `/run/` for runtime sockets and other temporary service resources.

The availability and mount configuration depend on the system.

### 🖆 Inspect Unix Domain Sockets

```bash
ss -x
```

Show listening Unix domain sockets:

```bash
ss -xl
```

### 🖆 Inspect Named Pipes

```bash
find /tmp -type p
```

This searches for named pipes under `/tmp`.

# 🗁 IPC in Windows

### 🖆 Windows IPC Mechanisms

Windows provides several native IPC mechanisms:

* Anonymous pipes.
* Named pipes.
* Shared memory through file mappings.
* Windows sockets.
* Remote Procedure Calls (RPC).
* Mailslots.
* Synchronization objects.
* COM communication mechanisms.

### 🖆 Windows Named Pipes

Windows named pipes allow communication between local or remote processes.

They support client-server communication and can operate in byte-stream or message-oriented modes.

### 🖆 Windows Shared Memory

Windows supports shared memory through file-mapping objects.

Common APIs include:

* `CreateFileMapping()`.
* `OpenFileMapping()`.
* `MapViewOfFile()`.
* `UnmapViewOfFile()`.

### 🖆 Windows IPC Inspection

PowerShell can inspect network connections and listening endpoints:

```powershell
Get-NetTCPConnection
```

Windows named-pipe endpoints can be inspected using suitable system utilities and administrative tools.

# 🗁 Practical Exercises

### 🖆 Exercise: Anonymous Pipe

1. Write a C program that creates a pipe.
2. Create a child process using `fork()`.
3. Send a message from the parent.
4. Read the message in the child.
5. Close unused file descriptors.
6. Wait for the child process to finish.

### 🖆 Exercise: Named Pipe

1. Create a FIFO using `mkfifo`.
2. Open two terminal sessions.
3. Write data from one terminal.
4. Read data from the other terminal.
5. Test blocking behavior.
6. Remove the FIFO.

### 🖆 Exercise: Shared Memory

1. Create a POSIX shared-memory object.
2. Map the object into memory.
3. Write data from one process.
4. Read the data from another process.
5. Add synchronization.
6. Clean up the shared-memory object.

### 🖆 Exercise: Unix Domain Socket

1. Create a local server socket.
2. Bind it to a filesystem pathname.
3. Listen for client connections.
4. Create a client.
5. Exchange messages.
6. Close both endpoints.
7. Remove the socket pathname.

### 🖆 Exercise: IPC Inspection

1. Create a System V shared-memory segment.
2. Inspect it using `ipcs -m`.
3. Create a message queue.
4. Inspect it using `ipcs -q`.
5. Remove the IPC objects.
6. Verify that the resources have been released.

# 🗁 Key Takeaways

* IPC enables processes to exchange information and coordinate execution.
* Shared memory provides efficient access to common data but requires synchronization.
* Pipes transfer byte streams between processes.
* Named pipes allow unrelated local processes to communicate.
* Message queues exchange discrete messages.
* Sockets support local and network communication.
* Signals provide lightweight event notification.
* Semaphores coordinate access to shared resources.
* File-based communication supports persistent data exchange.
* Synchronization prevents race conditions and inconsistent shared state.
* IPC permissions and input validation are essential for security.
* The appropriate IPC mechanism depends on performance, data model, process relationships, and application requirements.
