# User Space

User space is the execution environment where ordinary applications, user-level processes, and many operating system services run.

It provides a protected environment in which programs can execute without having unrestricted access to hardware or critical kernel resources.

The kernel manages privileged operations, while user-space programs interact with the kernel through controlled interfaces such as system calls, libraries, and device-specific APIs.

Understanding user space is essential for application development, Linux administration, process management, security engineering, and operating system architecture.

# 🗁 What Is User Space?

User space is the portion of a computer system's execution and virtual memory environment reserved for applications and other non-kernel software.

Typical user-space components include:

* Desktop applications.
* Command-line utilities.
* Shells.
* System services.
* Background processes.
* Application runtimes.
* System libraries.
* Database servers.
* Web servers.
* Graphical desktop environments.

Each process normally receives its own virtual address space, providing isolation from other processes and protected kernel memory.

### 🖆 Why User Space Exists

User space establishes a boundary between ordinary software and privileged operating system functionality.

Without this separation, a defective application could directly modify critical operating system memory or execute privileged hardware operations.

User-space isolation provides several benefits:

* **Security:** Restricts unauthorized access to protected resources.
* **Stability:** Limits the impact of application failures.
* **Isolation:** Prevents ordinary processes from freely accessing one another's memory.
* **Resource control:** Allows the kernel to manage CPU, memory, and device access.
* **Modularity:** Allows applications and services to operate independently of kernel implementation details.

# 🗁 User Space and Kernel Space

Modern operating systems separate ordinary application execution from privileged kernel execution.

### 🖆 User Space

User space contains application code and data that execute with restricted privileges.

Examples include:

* Web browsers.
* Text editors.
* Shell processes.
* Database servers.
* Application frameworks.
* Background services.

A user-space application cannot directly access arbitrary kernel memory or execute privileged CPU instructions.

### 🖆 Kernel Space

Kernel space contains the kernel's protected code and data.

It manages:

* Process scheduling.
* Virtual memory.
* Device drivers.
* Filesystems.
* Networking.
* Interrupt handling.
* Security enforcement.

### 🖆 Comparison

| Feature | User Space | Kernel Space |
|---|---|---|
| Execution privilege | Restricted | Privileged |
| Typical software | Applications and services | Kernel and kernel components |
| Memory access | Process address space | Protected kernel memory |
| Hardware access | Through controlled interfaces | Through privileged mechanisms |
| Failure impact | Usually process-level | Potentially system-wide |
| Resource management | Requests resources | Controls resource allocation |

### 🖆 User-to-Kernel Communication

User-space applications request privileged services through system calls.

Example:

```text
+--------------------------------+
|          User Space            |
|                                |
|  Application                   |
|       |                        |
|       v                        |
|  System Library                |
|       |                        |
+-------|------------------------+
        |
        | System Call
        v
+--------------------------------+
|         Kernel Space           |
|                                |
|  System Call Handler           |
|       |                        |
|       v                        |
|  Kernel Subsystems             |
|       |                        |
|       v                        |
|  Hardware / Device Drivers     |
|                                |
+--------------------------------+
        |
        | Return Result
        v
+--------------------------------+
|          User Space            |
|                                |
|  Application Continues         |
+--------------------------------+
```

The processor changes privilege level during the controlled transition. The application normally resumes execution in user mode after the kernel completes the requested operation.

# 🗁 User-Space Components

User space contains many different types of software, each serving a specific purpose.

### 🖆 Applications

Applications are programs designed to perform tasks for users or other software systems.

Examples include:

* Web browsers.
* Code editors.
* Image editors.
* Office applications.
* Database clients.
* Media players.

Applications generally use operating system APIs and libraries to access resources.

### 🖆 System Utilities

System utilities provide tools for managing and inspecting the operating system.

Linux examples include:

| Utility | Purpose |
|---|---|
| `ls` | List directory contents |
| `ps` | Display process information |
| `top` | Monitor running processes |
| `df` | Display filesystem usage |
| `free` | Display memory information |
| `ip` | Manage and inspect network interfaces |
| `systemctl` | Manage systemd services |
| `journalctl` | Inspect systemd journal logs |

These utilities execute in user space but frequently request information or operations from the kernel.

### 🖆 System Libraries

System libraries provide reusable functionality that applications can call.

They reduce the need for every application to implement common functionality independently.

Examples include:

* GNU C Library (glibc).
* musl libc.
* OpenSSL.
* libcurl.
* SQLite.
* Standard C++ libraries.

A system library may provide a convenient wrapper around a system call.

For example, an application can use the C library's `open()` function to request file access.

### 🖆 Shells

A shell is a user-space program that provides an interface for executing commands and interacting with the operating system.

Examples include:

* Bash.
* Zsh.
* Fish.
* PowerShell.
* Windows Command Prompt.

A shell interprets commands, starts programs, manages pipelines, and provides scripting functionality.

### 🖆 System Services

System services are background programs that provide functionality to applications or other system components.

Examples include:

* Logging services.
* Network management services.
* Authentication services.
* Scheduling services.
* Database services.
* Web server services.

On Linux systems using systemd, services are commonly managed through `systemctl`.

### 🖆 Application Runtimes

Application runtimes provide execution environments and supporting services for programs written in particular programming languages or frameworks.

Examples include:

* Java Virtual Machine (JVM).
* .NET Runtime.
* Node.js runtime.
* Python interpreter.
* WebAssembly runtimes.

These runtimes execute in user space and may use operating system APIs to manage files, memory, processes, and networking.

# 🗁 User-Space Processes

A process is an instance of a program that is currently executing.

Each process normally has its own virtual address space and operating system resources.

### 🖆 Process Address Space

A typical process address space may contain several logical regions.

```text
+-----------------------------+
|       High Addresses        |
+-----------------------------+
|          Stack              |
|   Local Variables           |
|   Function Call Frames      |
+-----------------------------+
|          Memory             |
|   Memory-Mapped Regions     |
|   Shared Libraries          |
+-----------------------------+
|           Heap              |
|   Dynamic Allocations       |
+-----------------------------+
|           Data              |
|   Initialized Global Data   |
|   Uninitialized Data        |
+-----------------------------+
|           Text              |
|   Executable Instructions   |
+-----------------------------+
|       Low Addresses         |
+-----------------------------+
```

This is a conceptual representation. Actual memory layouts vary by architecture, operating system, executable format, and process configuration.

### 🖆 Process Isolation

Operating systems isolate processes using virtual memory and hardware memory-protection mechanisms.

For example:

* Process A cannot ordinarily read Process B's private memory.
* Process B cannot arbitrarily modify Process A's memory.
* User-space processes cannot directly access protected kernel memory.

Controlled mechanisms such as shared memory and inter-process communication allow processes to exchange information when permitted.

### 🖆 Process Creation

On Linux, processes can be created through mechanisms such as `fork()` and `clone()`.

A common execution pattern is:

1. A process creates a child process.
2. The child process receives an execution context.
3. The child may replace its program image using an `exec` system call.
4. The parent may wait for the child to complete.

Example:

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    pid_t pid = fork();

    if (pid < 0) {
        perror("fork");
        return EXIT_FAILURE;
    }

    if (pid == 0) {
        printf("Child process: PID = %d\n", getpid());
        execlp("ls", "ls", "-la", (char *)NULL);

        perror("execlp");
        _exit(EXIT_FAILURE);
    }

    printf("Parent process: PID = %d\n", getpid());

    int status;
    waitpid(pid, &status, 0);

    printf("Child process finished.\n");

    return EXIT_SUCCESS;
}
```

Compile and execute:

```bash
gcc process.c -o process
./process
```

The example demonstrates process creation, program execution replacement, and parent-child synchronization.

# 🗁 User-Space Libraries and APIs

Applications use libraries and APIs to access operating system functionality without implementing low-level mechanisms themselves.

### 🖆 Standard Libraries

A standard library provides commonly used functions for programming tasks.

For example, the C standard library includes functions for:

* String manipulation.
* Memory allocation.
* Input and output.
* Mathematical operations.
* File handling.
* Process environment access.

Example:

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    char *message = malloc(100);

    if (message == NULL) {
        return EXIT_FAILURE;
    }

    snprintf(message, 100, "Hello from user space!");

    printf("%s\n", message);

    free(message);

    return EXIT_SUCCESS;
}
```

The program uses library functions such as `malloc()`, `snprintf()`, and `free()`.

The library may interact with the kernel when an operation requires operating system services.

### 🖆 System Libraries and System Calls

A system library is not the same thing as a system call.

Consider the relationship:

```text
Application
     |
     v
Library Function
     |
     v
System Call Wrapper
     |
     v
Kernel System Call Handler
     |
     v
Kernel Operation
```

For example:

* `printf()` is a C standard library function.
* `write()` is a Linux system call, commonly accessed through a C library wrapper.
* `malloc()` is a library function that may obtain additional memory using mechanisms such as `brk()` or `mmap()`.

Not every library function invokes a system call. Many perform their work entirely in user space.

### 🖆 Inspecting Library Dependencies

Linux provides tools for inspecting the shared libraries used by executable programs.

```bash
# Display shared library dependencies
ldd /bin/ls

# Inspect ELF executable metadata
readelf -h /bin/ls

# Display dynamic section information
readelf -d /bin/ls

# Inspect dynamically linked symbols
nm -D /bin/ls
```

These commands help developers understand how executable programs depend on system libraries.

# 🗁 User-Space Memory Management

Applications use memory through virtual address spaces managed by the operating system.

The kernel provides the underlying memory-management mechanisms, while user-space libraries and runtimes provide higher-level allocation interfaces.

### 🖆 Stack Memory

Stack memory is commonly used for:

* Local variables.
* Function parameters.
* Return addresses.
* Function call state.

Example:

```c
#include <stdio.h>

void calculate(void) {
    int first = 10;
    int second = 20;

    printf("%d\n", first + second);
}

int main(void) {
    calculate();
    return 0;
}
```

The local variables are typically stored in the function's stack frame, although compiler optimizations can change their actual placement.

### 🖆 Heap Memory

Heap memory supports dynamic allocation during program execution.

Example:

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int *numbers = malloc(5 * sizeof(int));

    if (numbers == NULL) {
        return EXIT_FAILURE;
    }

    for (int i = 0; i < 5; i++) {
        numbers[i] = (i + 1) * 10;
    }

    for (int i = 0; i < 5; i++) {
        printf("%d\n", numbers[i]);
    }

    free(numbers);

    return EXIT_SUCCESS;
}
```

The program requests memory dynamically and releases it when no longer needed.

### 🖆 Virtual Memory

Virtual memory provides each process with an address space that is translated into physical memory by the processor's memory-management hardware and operating system.

Benefits include:

* Process isolation.
* Simplified memory allocation.
* Memory protection.
* Demand paging.
* Shared memory.
* Memory-mapped files.

### 🖆 Memory Mapping

Applications can request memory mappings through interfaces such as `mmap()` on Linux.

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

    snprintf(memory, size, "Memory mapped in user space");

    printf("%s\n", (char *)memory);

    munmap(memory, size);

    return 0;
}
```

Compile and execute:

```bash
gcc memory.c -o memory
./memory
```

The kernel establishes the mapping, while the application accesses the resulting memory region.

# 🗁 User-Space Input and Output

Applications perform input and output operations through operating system interfaces.

Common operations include:

* Reading files.
* Writing files.
* Reading keyboard input.
* Displaying terminal output.
* Communicating with network services.
* Accessing devices through supported interfaces.

### 🖆 File Operations

Example in C:

```c
#include <fcntl.h>
#include <unistd.h>
#include <stdio.h>

int main(void) {
    int fd = open("example.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);

    if (fd < 0) {
        perror("open");
        return 1;
    }

    const char message[] = "Hello from user space!\n";

    if (write(fd, message, sizeof(message) - 1) < 0) {
        perror("write");
        close(fd);
        return 1;
    }

    close(fd);

    return 0;
}
```

The application uses file descriptors and system-call interfaces to request filesystem operations.

### 🖆 Standard Input, Output, and Error

Unix-like operating systems conventionally provide three standard file descriptors:

| Descriptor | Name | Purpose |
|---|---|---|
| `0` | stdin | Standard input |
| `1` | stdout | Standard output |
| `2` | stderr | Standard error |

Example:

```bash
# Redirect standard output
ls > output.txt

# Redirect standard error
ls /missing-directory 2> error.txt

# Redirect both standard output and error
ls /missing-directory > output.txt 2>&1

# Read input from a file
cat < output.txt
```

These interfaces allow processes to communicate through redirection and pipelines.

# 🗁 Inter-Process Communication in User Space

Inter-process communication (IPC) allows separate processes to exchange information and coordinate execution.

The kernel provides mechanisms that support communication and synchronization.

### 🖆 Pipes

Pipes provide a communication channel between processes.

Example:

```bash
ps aux | grep nginx
```

The output of `ps` is passed to `grep` through a pipe.

### 🖆 Named Pipes

Named pipes, also called FIFOs, provide communication through a filesystem-visible name.

Example:

```bash
# Create a named pipe
mkfifo mypipe

# Terminal 1: Read from the pipe
cat mypipe

# Terminal 2: Write to the pipe
echo "Hello through FIFO" > mypipe
```

### 🖆 Shared Memory

Shared memory allows multiple processes to access a common memory region.

It can provide efficient communication because processes exchange data through memory rather than copying every message through a traditional IPC mechanism.

Synchronization is still necessary when multiple processes access shared data concurrently.

### 🖆 Message Queues

Message queues allow processes to exchange discrete messages through a managed communication mechanism.

They can be useful when processes need structured message-based communication.

### 🖆 Sockets

Sockets provide communication endpoints for local or network-based communication.

Examples include:

* Unix domain sockets.
* TCP sockets.
* UDP sockets.

A local service may expose a Unix domain socket so other user-space applications can communicate with it.

# 🗁 User-Space Services and Daemons

A service is a program that provides functionality to other applications or system components.

A daemon is traditionally a background process that operates independently of an interactive terminal.

Many operating systems use service managers to start, stop, monitor, and restart services.

### 🖆 Examples of Linux Services

* SSH server.
* Web server.
* Database server.
* Logging service.
* Network manager.
* Time synchronization service.

### 🖆 Managing Services with systemd

```bash
# List running services
systemctl list-units --type=service --state=running

# Display service status
systemctl status ssh

# Start a service
sudo systemctl start ssh

# Stop a service
sudo systemctl stop ssh

# Restart a service
sudo systemctl restart ssh

# Enable a service at startup
sudo systemctl enable ssh

# Disable startup activation
sudo systemctl disable ssh
```

The service name may differ between distributions. For example, the SSH service may be named `ssh` or `sshd`.

### 🖆 Inspecting User-Space Services

```bash
# List processes
ps aux

# Search for a service process
pgrep -a sshd

# Display process tree
pstree

# Display service logs
journalctl -u ssh
```

These commands help administrators investigate background services and their behavior.

# 🗁 User-Space Security

User-space isolation is an important part of operating system security.

Applications execute with specific identities, permissions, capabilities, and resource restrictions.

### 🖆 User Identity

Processes normally execute under a user identity.

On Linux, process credentials commonly include:

* Real user ID.
* Effective user ID.
* Saved set-user-ID.
* Real group ID.
* Effective group ID.
* Supplementary group IDs.

These identities influence access-control decisions.

Inspect the current identity:

```bash
whoami
id
```

Inspect process credentials:

```bash
grep -E '^(Uid|Gid|Groups):' /proc/self/status
```

### 🖆 File Permissions

Linux file permissions control access for:

* The file owner.
* The owning group.
* Other users.

Example:

```bash
# Display permissions
ls -l

# Change file permissions
chmod 640 example.txt

# Change ownership
sudo chown alice:developers example.txt
```

### 🖆 Privilege Escalation

Some administrative operations require elevated privileges.

Linux commonly uses `sudo` to execute authorized commands with elevated permissions.

Example:

```bash
# Execute a command with elevated privileges
sudo systemctl restart nginx
```

Running a process with elevated privileges increases its access to system resources. Administrative privileges should therefore be granted carefully.

### 🖆 Sandboxing

Sandboxing restricts what an application can access or execute.

Examples include:

* Linux namespaces.
* Linux seccomp.
* AppArmor.
* SELinux.
* Flatpak sandboxing.
* Browser process isolation.

These mechanisms can limit filesystem access, process visibility, networking, system calls, and other capabilities.

# 🗁 User-Space vs Kernel-Space Networking

Networking functionality is distributed across kernel and user-space components.

The kernel commonly implements core networking mechanisms, while user-space applications provide services and protocols at higher levels.

### 🖆 Kernel Networking Responsibilities

Typical kernel networking responsibilities include:

* Network packet processing.
* IP routing.
* TCP and UDP implementation.
* Network interface handling.
* Socket infrastructure.
* Firewall hooks.
* Packet filtering.

### 🖆 User-Space Networking Responsibilities

User-space applications commonly handle:

* HTTP request processing.
* DNS resolver configuration and client operations.
* Web server functionality.
* Proxy services.
* Network monitoring.
* Application-level protocols.

The exact division of responsibilities varies by operating system and application architecture.

### 🖆 Example: Web Request

Consider a browser accessing a web server.

```text
Browser
   |
   v
HTTP Request
   |
   v
User-Space Networking Libraries
   |
   v
Socket Interface
   |
   v
Kernel TCP/IP Stack
   |
   v
Network Interface Driver
   |
   v
Network Hardware
```

The receiving side performs corresponding operations to deliver network data to the server application.

# 🗁 User-Space Monitoring and Debugging

User-space monitoring tools help developers and administrators inspect application behavior.

### 🖆 Process Inspection

```bash
# List all processes
ps aux

# Display process tree
pstree

# Inspect a process by PID
ps -p 1234 -o pid,ppid,user,%cpu,%mem,stat,cmd

# Find processes by name
pgrep -a nginx

# Display open files
lsof -p 1234
```

Replace example process IDs and process names with actual values.

### 🖆 Resource Monitoring

```bash
# Interactive process monitor
top

# Memory usage
free -h

# System activity
vmstat 1

# Disk activity
iostat -xz 1

# Network connections
ss -tulpen
```

Some commands may require additional packages.

### 🖆 System Call Tracing

`strace` helps developers understand how an application interacts with the kernel.

```bash
# Trace a command
strace ls

# Trace file operations
strace -e trace=%file ls

# Trace a running process
strace -p 1234

# Summarize system calls
strace -c ls
```

### 🖆 Debugging with GDB

GDB is a debugger commonly used to inspect application execution.

Example:

```bash
# Compile with debugging information
gcc -g program.c -o program

# Start debugger
gdb ./program
```

Useful GDB commands:

```text
break main
run
next
step
print variable
backtrace
continue
quit
```

These commands help developers investigate crashes, inspect variables, and understand program execution.

# 🗁 User-Space Programming Models

Different programming models are used to develop applications and services in user space.

### 🖆 Single-Process Applications

A single-process application executes within one process.

It may use one or multiple threads, depending on its architecture.

Examples include:

* Simple command-line utilities.
* Small desktop applications.
* Basic scripts.

### 🖆 Multi-Process Applications

A multi-process application uses multiple processes to separate functionality or improve isolation.

Examples include:

* Web browsers.
* Database systems.
* Application servers.
* Media processing software.

A browser may use separate processes for rendering, networking, extensions, and other responsibilities.

### 🖆 Multi-Threaded Applications

A multithreaded application uses multiple threads within one process.

Threads generally share the process's address space and many process resources.

Examples include:

* Web servers handling concurrent requests.
* Database worker threads.
* Background file processing.
* GUI applications with worker threads.

### 🖆 Event-Driven Applications

Event-driven applications respond to events such as network readiness, user input, timers, or file activity.

Examples include:

* Node.js applications.
* Asynchronous network servers.
* GUI event loops.
* High-concurrency applications.

These programming models can be combined. A single application may use multiple processes, multiple threads, and asynchronous event loops.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore User-Space Processes

Execute:

```bash
ps aux
pstree
top
```

Identify:

* Process IDs.
* Parent process IDs.
* User identities.
* CPU utilization.
* Memory utilization.
* Process states.

### 🖆 Exercise: Inspect Process Memory

Choose a process ID and execute:

```bash
cat /proc/PID/status
cat /proc/PID/maps
```

Replace `PID` with an actual process ID.

Identify:

* Virtual memory size.
* Resident memory size.
* Thread count.
* Memory mappings.
* Executable and shared-library regions.

### 🖆 Exercise: Inspect Shared Libraries

Execute:

```bash
ldd /bin/ls
```

Identify:

* Dynamic linker.
* Shared library dependencies.
* Library paths.

### 🖆 Exercise: Trace Application System Calls

Execute:

```bash
strace -e trace=file ls
```

Observe how the application requests filesystem-related operations.

### 🖆 Exercise: Create a User-Space IPC Example

Create a named pipe:

```bash
mkfifo communication.pipe
```

Open two terminal sessions.

In the first terminal:

```bash
cat communication.pipe
```

In the second terminal:

```bash
echo "Message from another process" > communication.pipe
```

Observe how two independent processes communicate through the pipe.

### 🖆 Exercise: Build a Small Process

Create `hello.c`:

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    printf("Hello from user space!\n");
    printf("Process ID: %d\n", getpid());
    printf("Parent process ID: %d\n", getppid());

    return 0;
}
```

Compile and execute:

```bash
gcc hello.c -o hello
./hello
```

Use `strace` to investigate the system calls made during execution.

# 🗁 Common Misconceptions

### 🖆 User Space Is the Same as the Desktop

Incorrect. User space includes command-line applications, background services, system utilities, application runtimes, and graphical applications.

A headless server can operate almost entirely through user-space services without a graphical desktop.

### 🖆 Every User-Space Program Uses System Calls for Every Operation

Incorrect. Many operations are completed entirely in user space.

For example, string manipulation and arithmetic generally do not require kernel interaction.

### 🖆 User Space Cannot Access Hardware at All

Incorrect. User-space applications can access hardware through controlled operating system interfaces, device APIs, and specific permission mechanisms.

The restriction is against unrestricted direct access to protected hardware resources.

### 🖆 Every Process Has Its Own Physical RAM

Incorrect. Processes generally have separate virtual address spaces, but their memory mappings may share physical pages through shared libraries, shared memory, copy-on-write, and other mechanisms.

### 🖆 A Process and a Program Are the Same Thing

Incorrect. A program is executable code and associated resources. A process is an executing instance of a program with its own execution context and operating system resources.

# 🗁 Knowledge Check

1. What is user space?
2. Why do operating systems separate user space from kernel space?
3. What are common user-space components?
4. What is the difference between an application and a system service?
5. How do user-space programs access kernel services?
6. What is the relationship between a system library and a system call?
7. What is process isolation?
8. What is the difference between stack memory and heap memory?
9. How does virtual memory help isolate processes?
10. What are the three standard Unix file descriptors?
11. What is inter-process communication?
12. What is the difference between a pipe and a named pipe?
13. How do user-space services interact with the kernel?
14. What is the purpose of application sandboxing?
15. How can `strace` help debug an application?
16. What is the difference between a multithreaded and a multiprocess application?

# 🗁 Key Takeaways

* User space is the protected execution environment for ordinary applications and many system services.
* Applications generally operate with restricted privileges.
* The kernel provides controlled access to hardware and privileged system resources.
* User-space components include applications, libraries, shells, utilities, services, and runtimes.
* Each process normally receives an isolated virtual address space.
* Libraries provide reusable functionality and may wrap system calls.
* User-space applications communicate through IPC mechanisms such as pipes, sockets, and shared memory.
* Operating systems use identities, permissions, and sandboxing to control user-space access.
* Monitoring and debugging tools help developers inspect application behavior.
* Understanding user space is essential for understanding the interaction between applications and the kernel.

# 🗁 Further Reading

* [Linux man-pages: Overview](https://man7.org/linux/man-pages/man7/overview.7.html)
* [Linux man-pages: System Calls](https://man7.org/linux/man-pages/man2/syscalls.2.html)
* [GNU C Library Documentation](https://www.gnu.org/software/libc/manual/)
* [Linux procfs Documentation](https://docs.kernel.org/filesystems/proc.html)
* [Linux Memory Management Documentation](https://docs.kernel.org/mm/)
* [strace Documentation](https://strace.io/)
* [GDB Documentation](https://sourceware.org/gdb/documentation/)
