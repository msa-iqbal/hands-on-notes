# System Calls

System calls are the fundamental interface through which user-space programs request services from the operating system kernel.

Applications use system calls to perform operations that require kernel-managed resources or privileged functionality, such as reading files, creating processes, allocating memory mappings, and communicating over networks.

System calls establish a controlled boundary between user-space applications and kernel-space functionality.

Understanding system calls is essential for systems programming, Linux development, operating system internals, application debugging, and performance engineering.

# 🗁 What Is a System Call?

A system call is a mechanism that allows a user-space program to request a service from the kernel.

Applications cannot directly execute arbitrary privileged operations. Instead, they invoke system calls through a processor-supported transition mechanism.

Common system call operations include:

* Creating and managing processes.
* Opening, reading, and writing files.
* Allocating virtual memory mappings.
* Creating network sockets.
* Communicating between processes.
* Managing permissions and credentials.
* Waiting for events.
* Accessing system information.

For example, when an application reads a file, it requests the operation through a system call. The kernel validates the request, performs the necessary work, and returns a result.

### 🖆 Why System Calls Are Necessary

System calls provide a controlled mechanism for accessing protected operating system resources.

They offer several important benefits:

* **Protection:** Applications cannot arbitrarily execute privileged operations.
* **Resource management:** The kernel coordinates access to shared resources.
* **Hardware abstraction:** Applications do not need to implement device-specific operations.
* **Standardization:** Programs use consistent interfaces for common operations.
* **Isolation:** The kernel validates access to protected resources.
* **Portability:** Applications can use documented operating system interfaces rather than directly controlling hardware.

# 🗁 System Call Architecture

A system call involves communication between user-space software and the kernel.

The application usually interacts with a system library or runtime, which prepares and invokes the appropriate system call mechanism.

### 🖆 System Call Execution Flow

```text
+--------------------------------+
|        User Application        |
+--------------------------------+
                |
                v
+--------------------------------+
|       Library / Wrapper        |
+--------------------------------+
                |
                v
+--------------------------------+
|     System Call Interface      |
+--------------------------------+
                |
                v
+--------------------------------+
|       CPU Privilege Change     |
+--------------------------------+
                |
                v
+--------------------------------+
|       Kernel Entry Handler     |
+--------------------------------+
                |
                v
+--------------------------------+
|      System Call Dispatcher    |
+--------------------------------+
                |
                v
+--------------------------------+
|       Kernel Subsystem         |
|                                |
| Process | Memory | Filesystem  |
| Network | Security | Drivers   |
+--------------------------------+
                |
                v
+--------------------------------+
|        Return to User          |
+--------------------------------+
```

The diagram represents a simplified conceptual model. Actual implementation details depend on the processor architecture and operating system.

### 🖆 Step-by-Step Execution

A typical system call follows this sequence:

1. An application requests an operating system service.
2. A library wrapper prepares the arguments.
3. The system call number and arguments are placed in the required processor registers or memory locations.
4. The application executes a system call instruction or equivalent architecture-specific mechanism.
5. The processor transitions into a privileged execution mode.
6. The kernel identifies the requested system call.
7. The kernel validates arguments, permissions, and resource availability.
8. The relevant kernel subsystem performs the operation.
9. The kernel places the result or error information in the appropriate return location.
10. Execution returns to user space.

The transition changes execution privilege, but it does not necessarily cause a process or thread context switch.

# 🗁 System Call vs API vs Library Function

These concepts are related but represent different abstraction levels.

### 🖆 Application Programming Interface (API)

An API defines how software components communicate with each other.

It specifies functions, parameters, data structures, and expected behavior.

Examples include:

* POSIX API.
* Win32 API.
* Linux system call interface.
* macOS system frameworks.

An API may expose functionality that is implemented entirely in user space or through kernel services.

### 🖆 Library Function

A library function is reusable code provided by a software library.

It may:

* Perform calculations.
* Manipulate data.
* Manage memory.
* Invoke one or more system calls.
* Combine multiple operating system operations.

Examples include:

* `printf()`
* `malloc()`
* `strlen()`
* `fopen()`
* `pthread_create()`

Not every library function invokes a system call.

### 🖆 System Call

A system call is a controlled entry point into kernel functionality.

Examples include:

* `read()`
* `write()`
* `openat()`
* `close()`
* `mmap()`
* `fork()`
* `execve()`

### 🖆 Comparison

| Concept | Purpose | Example |
|---|---|---|
| API | Defines a software interface | POSIX |
| Library function | Provides reusable implementation | `printf()` |
| System call | Requests a kernel service | `write()` |
| Kernel function | Performs internal kernel work | Filesystem operation handler |

### 🖆 Example: Printing Text

Consider:

```c
#include <stdio.h>

int main(void) {
    printf("Hello, World!\n");
    return 0;
}
```

The `printf()` function is provided by the C standard library.

A typical execution path is:

```text
printf()
    |
    v
C Standard Library
    |
    v
Buffered Output Handling
    |
    v
write()
    |
    v
Linux Kernel
    |
    v
File Descriptor Output
```

The actual number of system calls depends on buffering and execution behavior. A `printf()` call does not necessarily invoke `write()` immediately.

# 🗁 System Call Categories

System calls are commonly grouped according to the type of operating system service they provide.

### 🖆 Process Control

Process-control system calls manage process creation, execution, synchronization, and termination.

Common operations include:

* Creating a process.
* Executing a program.
* Waiting for a child process.
* Terminating a process.
* Retrieving process information.

Linux examples:

| System call | Purpose |
|---|---|
| `fork()` | Create a child process |
| `clone()` | Create a process or thread with selected shared resources |
| `execve()` | Execute a program |
| `wait4()` | Wait for a child process |
| `exit()` | Terminate the calling process |
| `getpid()` | Retrieve the calling process ID |
| `kill()` | Send a signal to a process |

Example:

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    pid_t pid = fork();

    if (pid < 0) {
        perror("fork");
        return 1;
    }

    if (pid == 0) {
        printf("Child PID: %d\n", getpid());
    } else {
        printf("Parent PID: %d\n", getpid());
        waitpid(pid, NULL, 0);
    }

    return 0;
}
```

The program creates a child process and waits for it to finish.

### 🖆 File Management

File-management system calls allow applications to access filesystem objects.

Common operations include:

* Opening files.
* Reading file contents.
* Writing data.
* Closing file descriptors.
* Creating files.
* Removing files.
* Changing file metadata.

Linux examples:

| System call | Purpose |
|---|---|
| `openat()` | Open a file relative to a directory file descriptor |
| `read()` | Read data |
| `write()` | Write data |
| `close()` | Close a file descriptor |
| `unlink()` | Remove a directory entry |
| `rename()` | Rename a filesystem entry |
| `stat()` | Retrieve file metadata |

Example:

```c
#include <fcntl.h>
#include <unistd.h>
#include <stdio.h>

int main(void) {
    int fd = open("example.txt", O_RDONLY);

    if (fd < 0) {
        perror("open");
        return 1;
    }

    char buffer[128];

    ssize_t bytes = read(fd, buffer, sizeof(buffer));

    if (bytes < 0) {
        perror("read");
        close(fd);
        return 1;
    }

    write(STDOUT_FILENO, buffer, (size_t)bytes);

    close(fd);

    return 0;
}
```

### 🖆 Memory Management

Memory-related system calls and interfaces allow processes to manage virtual memory.

Common operations include:

* Mapping memory.
* Unmapping memory.
* Changing memory protections.
* Managing process data segments.
* Synchronizing mapped memory with storage.

Linux examples:

| System call | Purpose |
|---|---|
| `mmap()` | Create a memory mapping |
| `munmap()` | Remove a memory mapping |
| `mprotect()` | Change memory protection |
| `brk()` | Change the process data-segment boundary |
| `madvise()` | Provide memory usage advice |

Example:

```c
#include <stdio.h>
#include <sys/mman.h>
#include <unistd.h>

int main(void) {
    size_t size = (size_t)getpagesize();

    void *memory = mmap(
        NULL,
        size,
        PROT_READ | PROT_WRITE,
        MAP_PRIVATE | MAP_ANONYMOUS,
        -1,
        0
    );

    if (memory == MAP_FAILED) {
        perror("mmap");
        return 1;
    }

    snprintf(memory, size, "Hello from mapped memory");

    printf("%s\n", (char *)memory);

    munmap(memory, size);

    return 0;
}
```

### 🖆 Device Management

Device-related system calls provide mechanisms for accessing and controlling device interfaces.

Examples include:

* Opening device files.
* Reading device data.
* Writing device data.
* Configuring device-specific operations.

Linux examples:

* `openat()`
* `read()`
* `write()`
* `ioctl()`
* `close()`

The `ioctl()` system call is commonly used for device-specific control operations.

### 🖆 Information Maintenance

Information-related system calls retrieve or update information about the system and executing processes.

Examples include:

* `getpid()`
* `getuid()`
* `getgid()`
* `uname()`
* `gettimeofday()`
* `clock_gettime()`

These interfaces provide information about process identity, system characteristics, and time.

### 🖆 Communication

Communication system calls allow processes to exchange information.

Common mechanisms include:

* Pipes.
* Sockets.
* Shared memory.
* Signals.
* Message queues.

Linux examples:

| System call | Purpose |
|---|---|
| `pipe()` | Create a pipe |
| `socket()` | Create a communication endpoint |
| `bind()` | Associate a socket with an address |
| `listen()` | Mark a stream socket as accepting connections |
| `accept()` | Accept a connection |
| `connect()` | Initiate a connection |
| `sendto()` | Send a message |
| `recvfrom()` | Receive a message |

### 🖆 Protection and Security

Security-related system calls manage credentials, permissions, and access restrictions.

Examples include:

* `setuid()`
* `setgid()`
* `chmod()`
* `chown()`
* `access()`
* `capget()`
* `capset()`

These operations allow the operating system to enforce identity and access-control policies.

# 🗁 System Call Arguments and Return Values

System calls receive arguments and return results according to the operating system's ABI (Application Binary Interface).

The ABI defines low-level conventions such as argument locations, return-value handling, and system call numbering.

### 🖆 System Call Arguments

Arguments may represent:

* File descriptors.
* Memory addresses.
* Buffer lengths.
* Flags.
* Process identifiers.
* Pointers to structures.
* Numeric configuration values.

For example, Linux `read()` accepts three arguments:

```c
ssize_t read(int fd, void *buffer, size_t count);
```

Where:

* `fd` identifies the file descriptor.
* `buffer` points to the destination memory.
* `count` specifies the maximum number of bytes to read.

### 🖆 Return Values

System calls return values indicating success or failure.

Examples:

| System call | Successful result |
|---|---|
| `read()` | Number of bytes read |
| `write()` | Number of bytes written |
| `openat()` | New file descriptor |
| `close()` | `0` |
| `fork()` | Child PID in parent; `0` in child |
| `mmap()` | Address of mapped region |

Some operations may complete partially.

For example, `read()` can return fewer bytes than requested without indicating an error.

### 🖆 Error Handling

On Linux, the raw system call interface generally represents errors using negative error numbers.

The C library wrappers commonly translate these into:

* A return value of `-1`.
* An appropriate error code stored in `errno`.

Example:

```c
#include <stdio.h>
#include <fcntl.h>
#include <errno.h>
#include <string.h>
#include <unistd.h>

int main(void) {
    int fd = open("missing.txt", O_RDONLY);

    if (fd == -1) {
        printf("Error: %s\n", strerror(errno));
        return 1;
    }

    close(fd);

    return 0;
}
```

Possible errors include:

| Error | Meaning |
|---|---|
| `EACCES` | Permission denied |
| `ENOENT` | File or directory does not exist |
| `EBADF` | Invalid file descriptor |
| `ENOMEM` | Insufficient memory |
| `EINTR` | Operation interrupted by a signal |
| `EINVAL` | Invalid argument |

Applications should handle errors according to the semantics of each system call.

# 🗁 Linux System Call Mechanism

Linux provides a system call interface through which user-space programs request kernel services.

The exact mechanism depends on the processor architecture.

### 🖆 System Call Numbers

Linux assigns system call numbers to identify specific operations.

The kernel uses the supplied system call number to determine which handler should process the request.

System call numbers are architecture-specific and should not be assumed to be identical across processor architectures.

On Linux, the `syscall` utility and architecture-specific headers provide ways to inspect these interfaces.

### 🖆 x86-64 System Call Convention

On Linux x86-64, the `syscall` instruction is commonly used to enter the kernel.

The conventional register mapping is:

| Register | Purpose |
|---|---|
| `rax` | System call number and return value |
| `rdi` | First argument |
| `rsi` | Second argument |
| `rdx` | Third argument |
| `r10` | Fourth argument |
| `r8` | Fifth argument |
| `r9` | Sixth argument |

The `syscall` instruction also has architectural effects on registers and control flow.

Other architectures use different conventions.

### 🖆 Inspecting System Call Numbers

On many Linux systems, architecture-specific syscall definitions can be found in header files.

```bash
# Locate syscall definitions
grep -R "__NR_read" /usr/include/asm* /usr/include/x86_64-linux-gnu/asm 2>/dev/null

# Inspect syscall-related headers
ls /usr/include/asm-generic/unistd.h
```

Header locations vary by distribution and architecture.

# 🗁 System Call vs Context Switch

A system call and a context switch are different operating system concepts.

### 🖆 System Call

A system call transfers execution from user space into the kernel so a process can request a privileged service.

The calling thread may continue running after the kernel completes the request.

### 🖆 Context Switch

A context switch changes the CPU execution context from one thread or process to another.

The operating system saves the state of the previous execution context and restores the state of the next one.

### 🖆 Comparison

| Feature | System Call | Context Switch |
|---|---|---|
| Purpose | Request kernel service | Change executing thread |
| Privilege transition | Usually occurs | Not inherently required |
| Execution context | May remain the same | Changes |
| Scheduler involvement | Not always | Typically involved |
| Example | `read()` | Switch from thread A to B |

A system call may cause a context switch if the calling thread blocks, yields execution, or otherwise becomes unable to continue.

However, many system calls complete without switching to another thread.

# 🗁 Blocking and Non-Blocking System Calls

System calls can differ in how they behave when the requested operation cannot complete immediately.

### 🖆 Blocking Operations

A blocking operation may suspend the calling thread until the requested event or resource becomes available.

Examples include:

* Reading from an empty pipe.
* Accepting a network connection.
* Waiting for a child process.
* Reading from certain devices.

Example:

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    char buffer[100];

    printf("Enter text: ");

    ssize_t bytes = read(STDIN_FILENO, buffer, sizeof(buffer));

    if (bytes > 0) {
        write(STDOUT_FILENO, buffer, (size_t)bytes);
    }

    return 0;
}
```

The `read()` call may block while waiting for input.

### 🖆 Non-Blocking Operations

A non-blocking operation returns promptly when the requested operation cannot proceed immediately.

On Linux, file descriptors can often be configured with `O_NONBLOCK`.

Example:

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <errno.h>

int main(void) {
    int flags = fcntl(STDIN_FILENO, F_GETFL);

    if (flags == -1) {
        perror("fcntl");
        return 1;
    }

    if (fcntl(STDIN_FILENO, F_SETFL, flags | O_NONBLOCK) == -1) {
        perror("fcntl");
        return 1;
    }

    char buffer[100];

    ssize_t bytes = read(STDIN_FILENO, buffer, sizeof(buffer));

    if (bytes == -1) {
        if (errno == EAGAIN || errno == EWOULDBLOCK) {
            printf("No input is currently available.\n");
        } else {
            perror("read");
        }
    }

    return 0;
}
```

Non-blocking operations are especially useful in event-driven network servers and high-concurrency applications.

### 🖆 Readiness Notification

Operating systems provide mechanisms for monitoring multiple file descriptors without continuously blocking on one operation.

Linux examples include:

* `select()`
* `poll()`
* `epoll_wait()`

These mechanisms are commonly used in event-driven networking applications.

# 🗁 Important Linux System Calls

### 🖆 File System Calls

```bash
# Trace file-related operations
strace -e trace=%file ls

# Trace read and write operations
strace -e trace=read,write cat /etc/hostname

# Trace file descriptor operations
strace -e trace=desc ls
```

### 🖆 Process System Calls

```bash
# Trace process creation and execution
strace -e trace=process sh -c 'echo hello'

# Display process information
ps aux

# Inspect the current process ID
echo $$
```

### 🖆 Memory System Calls

```bash
# Trace memory mapping operations
strace -e trace=memory ls
```

### 🖆 Network System Calls

```bash
# Trace network-related operations
strace -e trace=%network curl https://example.com
```

### 🖆 Time-Related System Calls

```bash
# Trace clock-related system calls
strace -e trace=clock_nanosleep,nanosleep,date sleep 1
```

The exact system calls observed depend on the application, runtime, architecture, and library implementation.

# 🗁 System Call Performance

System calls introduce overhead because execution must cross the user/kernel boundary and the kernel must validate and process requests.

Performance depends on several factors:

* Processor architecture.
* System call implementation.
* Kernel configuration.
* Cache behavior.
* Argument validation.
* Resource contention.
* Whether the operation blocks.
* Amount of data transferred.

### 🖆 Reducing System Call Overhead

Applications can reduce unnecessary system call activity through:

* Buffered I/O.
* Batch processing.
* Efficient memory mapping.
* Asynchronous I/O where appropriate.
* Reusing connections and file descriptors.
* Reducing unnecessary filesystem operations.
* Using suitable IPC mechanisms.

For example, writing a large amount of data in fewer operations can reduce the overhead associated with repeated small writes.

### 🖆 Measuring System Calls

Linux provides tools for measuring and analyzing system call behavior.

```bash
# Summarize system calls
strace -c ls

# Display timing information
strace -T ls

# Display system call timestamps
strace -tt ls

# Trace only write operations
strace -e trace=write ls
```

For more advanced analysis, tools such as `perf`, eBPF, and `bpftrace` can provide additional performance information.

# 🗁 System Calls Across Operating Systems

Different operating systems expose different system call interfaces and conventions.

### 🖆 Linux

Linux provides a large system call interface used by native applications and system libraries.

Common examples include:

* `read()`
* `write()`
* `openat()`
* `mmap()`
* `clone()`
* `execve()`

### 🖆 Windows

Windows provides system services through the Windows NT architecture.

Applications commonly use Win32 APIs, which may eventually invoke lower-level native system services.

Important Windows interfaces include:

* `CreateFile()`
* `ReadFile()`
* `WriteFile()`
* `CreateProcess()`
* `VirtualAlloc()`

These are commonly used Windows APIs, not direct equivalents of Linux system calls.

### 🖆 macOS

macOS provides system services through its XNU kernel and associated system frameworks.

Applications commonly use APIs provided by frameworks and libraries, including:

* Foundation.
* Core Foundation.
* POSIX interfaces.
* Mach interfaces.

The underlying system call and kernel interfaces differ from Linux.

### 🖆 Cross-Platform Development

Portable applications should generally use standardized APIs or platform-specific abstraction layers instead of hardcoding system call numbers.

POSIX provides a standardized programming interface for many Unix-like operating systems, although actual system call implementations remain platform-specific.

# 🗁 Practical Exercises

### 🖆 Exercise: Trace Basic System Calls

Execute:

```bash
strace ls
```

Identify system calls related to:

* File access.
* Directory operations.
* Memory mappings.
* Process initialization.
* Output.

### 🖆 Exercise: Compare Library Functions and System Calls

Create `output.c`:

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    printf("Message from printf\n");

    write(STDOUT_FILENO, "Message from write\n", 19);

    return 0;
}
```

Compile and trace:

```bash
gcc output.c -o output
strace -e trace=write ./output
```

Observe the output and explain why the library function and system call are different abstraction levels.

### 🖆 Exercise: Inspect File Operations

Execute:

```bash
strace -e trace=openat,read,write,close cat /etc/hostname
```

Identify:

* Which file is opened.
* Which descriptor is returned.
* Which operation reads file contents.
* Which descriptor receives terminal output.
* When descriptors are closed.

### 🖆 Exercise: Inspect Process Creation

Execute:

```bash
strace -f -e trace=process sh -c 'echo hello'
```

Observe how process creation and program execution are represented in the trace.

### 🖆 Exercise: Investigate Memory Mappings

Execute:

```bash
strace -e trace=mmap,munmap,brk ls
```

Identify memory-management operations used by the application and its libraries.

### 🖆 Exercise: Build a Simple System Call Program

Create `syscall.c`:

```c
#include <unistd.h>
#include <string.h>

int main(void) {
    const char *message = "Hello through write system call!\n";

    write(STDOUT_FILENO, message, strlen(message));

    return 0;
}
```

Compile and execute:

```bash
gcc syscall.c -o syscall
./syscall
```

Trace the program:

```bash
strace -e trace=write ./syscall
```

Observe the relationship between the C library wrapper and the kernel interface.

# 🗁 Common Misconceptions

### 🖆 Every API Function Is a System Call

Incorrect. APIs and library functions can execute entirely in user space. Only operations requiring kernel services need to cross the kernel boundary.

### 🖆 Every System Call Causes a Context Switch

Incorrect. A system call can return to the same thread without scheduling another thread.

### 🖆 System Calls Are the Same Across All Operating Systems

Incorrect. System call interfaces, numbers, conventions, and implementations differ between operating systems and processor architectures.

### 🖆 Applications Can Invoke Any Kernel Function Directly

Incorrect. Applications use controlled system call interfaces. They cannot arbitrarily invoke internal kernel functions from ordinary user-space execution.

### 🖆 Every System Call Transfers Large Amounts of Data

Incorrect. Some system calls exchange only small values, while others operate on buffers, memory mappings, or complex structures.

### 🖆 A Successful System Call Always Completes the Entire Requested Operation

Incorrect. Some operations can complete partially. Applications must inspect return values and handle incomplete operations appropriately.

# 🗁 Knowledge Check

1. What is a system call?
2. Why do applications need system calls?
3. What happens during a user-to-kernel privilege transition?
4. What is the difference between an API, library function, and system call?
5. What are the major categories of system calls?
6. What is the purpose of `fork()`?
7. What is the difference between `fork()` and `execve()`?
8. What does `mmap()` do?
9. How are system call arguments passed to the kernel?
10. How are errors commonly represented by Linux C library wrappers?
11. What is the difference between a system call and a context switch?
12. What is the difference between blocking and non-blocking operations?
13. Why are `select()`, `poll()`, and `epoll_wait()` useful?
14. How can `strace` help investigate application behavior?
15. Why can excessive system calls reduce application performance?
16. Why should portable applications avoid hardcoded system call numbers?

# 🗁 Key Takeaways

* System calls provide the controlled interface between user-space applications and kernel services.
* They allow applications to access protected operating system resources.
* System calls cover process management, filesystems, memory, devices, networking, and security.
* Libraries provide convenient wrappers around many system calls.
* System call arguments and return values follow architecture-specific ABI conventions.
* Linux commonly reports wrapper-level errors through `errno`.
* A system call does not necessarily cause a context switch.
* Blocking and non-blocking operations have different execution behavior.
* Tools such as `strace` help inspect system call activity.
* Understanding system calls provides the foundation for studying process management, threading, filesystems, networking, and memory management.

# 🗁 Further Reading

* [Linux man-pages: System Calls](https://man7.org/linux/man-pages/man2/syscalls.2.html)
* [Linux man-pages: syscall(2)](https://man7.org/linux/man-pages/man2/syscall.2.html)
* [Linux Kernel Documentation](https://docs.kernel.org/)
* [Linux System Call Table](https://syscalls.mebeim.net/)
* [The Open Group: POSIX Specifications](https://pubs.opengroup.org/onlinepubs/9799919799/)
* [strace Documentation](https://strace.io/)
* [System V Application Binary Interface](https://www.sco.com/developers/devspecs/abi386-4.pdf)
