# Process vs Thread

Processes and threads are fundamental execution concepts in modern operating systems.

A process represents an executing program with its own virtual address space and operating system resources. A thread represents an execution flow within a process.

An operating system uses processes and threads to execute applications, manage concurrency, isolate workloads, and distribute work across CPU cores.

Understanding their differences is essential for systems programming, application architecture, performance optimization, and concurrent software development.

# 🗁 What Is a Process?

A process is an instance of a program being executed by an operating system.

When a program starts, the operating system creates a process and establishes the resources required for its execution.

A process typically includes:

* A virtual address space.
* Executable instructions.
* Global and static data.
* Heap memory.
* One or more thread stacks.
* Open file descriptors.
* Process credentials.
* Signal-related state.
* Scheduling and accounting information.

A process is more than the executable file stored on disk. It is an active execution environment managed by the operating system.

### 🖆 Program vs Process

A program and a process are related but different concepts.

| Program | Process |
|---|---|
| Static executable code | Running instance of a program |
| Stored on storage | Managed in memory and kernel data structures |
| Does not necessarily execute | Represents active execution |
| Can be launched multiple times | Each launch can create a separate process |
| Contains instructions and static data | Has execution state and allocated resources |

For example, opening the same text editor twice may create two independent processes, depending on how the application is designed.

### 🖆 Process Example

On Linux, execute:

```bash
# Display running processes
ps aux

# Start a background process
sleep 300 &

# Display the shell's background job
jobs

# Find the process ID
pgrep -a sleep

# Terminate the process
pkill -x sleep
```

The `sleep` command creates a process that remains active for the specified duration unless terminated earlier.

# 🗁 What Is a Thread?

A thread is an execution unit within a process.

A process can contain one or multiple threads. Each thread executes instructions independently while sharing many resources belonging to the same process.

Threads within a process generally share:

* Virtual address space.
* Executable code.
* Global variables.
* Heap memory.
* Open file descriptors.
* Process credentials.
* Many process-level resources.

Each thread maintains its own execution state, including:

* Thread ID.
* Program counter.
* CPU registers.
* Stack.
* Scheduling state.
* Thread-local storage.

### 🖆 Why Threads Exist

Threads allow applications to perform multiple activities within a single process.

Common use cases include:

* Handling multiple client connections.
* Performing background tasks.
* Processing data concurrently.
* Keeping graphical interfaces responsive.
* Running independent application components.
* Performing parallel computations.

### 🖆 Thread Example

Consider a web server handling multiple client requests.

```text
Web Server Process
|
+-- Main Thread
|     |
|     +-- Accept Connections
|
+-- Worker Thread 1
|     |
|     +-- Handle Client A
|
+-- Worker Thread 2
|     |
|     +-- Handle Client B
|
+-- Worker Thread 3
      |
      +-- Handle Client C
```

All worker threads belong to the same process and can access shared application memory.

# 🗁 Process Memory and Thread Memory

Memory organization is one of the most important differences between processes and threads.

### 🖆 Process Address Space

Each process normally has an independent virtual address space.

A simplified process memory layout contains:

```text
+-----------------------------+
|           Stack             |
+-----------------------------+
|     Memory Mappings         |
+-----------------------------+
|            Heap             |
+-----------------------------+
|       Initialized Data      |
+-----------------------------+
|     Uninitialized Data      |
+-----------------------------+
|       Program Code          |
+-----------------------------+
```

The operating system and processor's memory-management hardware enforce access restrictions between processes.

### 🖆 Thread Memory Layout

Threads within the same process share the process's address space, but each thread has its own stack and execution context.

```text
+--------------------------------------+
|             Process                  |
|                                      |
|  Shared Address Space                |
|  +--------------------------------+  |
|  | Program Code                   |  |
|  | Global Variables               |  |
|  | Heap                           |  |
|  | Shared Libraries               |  |
|  +--------------------------------+  |
|                                      |
|  Thread 1             Thread 2       |
|  +-------------+      +-------------+|
|  | Registers   |      | Registers   ||
|  | Stack       |      | Stack       ||
|  | PC          |      | PC          ||
|  +-------------+      +-------------+|
+--------------------------------------+
```

Each thread has an independent stack, which normally contains its own function call frames and local execution state.

### 🖆 Shared and Private Resources

| Resource | Separate Processes | Threads in Same Process |
|---|---|---|
| Virtual address space | Normally separate | Shared |
| Code mappings | May share physical pages | Shared |
| Global variables | Normally separate | Shared |
| Heap | Normally separate | Shared |
| Stack | Separate per process/thread | Separate per thread |
| CPU registers | Separate execution context | Separate execution context |
| File descriptors | Separate descriptor tables by default | Shared process descriptor table |
| Process credentials | Separate process attributes | Generally shared process credentials |

The operating system may support explicit resource sharing between processes through shared memory, inherited descriptors, and other IPC mechanisms.

# 🗁 Process Creation and Thread Creation

Processes and threads are created using different operating system mechanisms.

### 🖆 Process Creation in Linux

Linux provides mechanisms such as:

* `fork()`
* `vfork()`
* `clone()`
* `clone3()`

The traditional `fork()` operation creates a child process with a logically separate address space.

Modern Linux commonly uses copy-on-write to avoid immediately copying all physical memory pages.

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
        printf("Child process: %d\n", getpid());
    } else {
        printf("Parent process: %d\n", getpid());
        waitpid(pid, NULL, 0);
    }

    return 0;
}
```

The parent and child execute independently after `fork()`.

### 🖆 Thread Creation in Linux

POSIX threads, commonly called pthreads, provide a standard threading API on many Unix-like systems.

Example:

```c
#include <stdio.h>
#include <pthread.h>

void *worker(void *argument) {
    const char *message = argument;

    printf("Worker: %s\n", message);

    return NULL;
}

int main(void) {
    pthread_t thread;

    int result = pthread_create(
        &thread,
        NULL,
        worker,
        "Hello from a thread"
    );

    if (result != 0) {
        fprintf(stderr, "pthread_create failed: %d\n", result);
        return 1;
    }

    pthread_join(thread, NULL);

    printf("Main thread finished.\n");

    return 0;
}
```

Compile using:

```bash
gcc thread.c -o thread -pthread
```

Execute:

```bash
./thread
```

The main thread creates a worker thread and waits for it using `pthread_join()`.

# 🗁 Process vs Thread: Detailed Comparison

### 🖆 Core Differences

| Feature | Process | Thread |
|---|---|---|
| Definition | Executing program instance | Execution unit within a process |
| Address space | Normally independent | Shared with process threads |
| Resource ownership | Owns process resources | Uses process resources |
| Stack | At least one execution stack | Own stack |
| Registers | Own execution state | Own execution state |
| Communication | Often requires IPC | Can communicate through shared memory |
| Isolation | Stronger by default | Weaker within the same process |
| Creation overhead | Usually higher | Usually lower |
| Context switching | May involve address-space changes | May avoid address-space changes |
| Failure impact | Often limited to process | May affect the entire process |
| Synchronization | IPC synchronization | Shared-memory synchronization |

These are general characteristics, not absolute performance guarantees. Actual overhead depends on the operating system, workload, hardware, and implementation.

### 🖆 Resource Ownership

A process owns resources such as its virtual address space and process-level file descriptor table.

Threads share many of these resources.

For example, if one thread opens a file, another thread in the same process can generally access the resulting file descriptor.

However, each thread still maintains independent execution state.

### 🖆 Isolation

Separate processes provide stronger isolation because each process normally has a separate virtual address space.

Threads share memory, so a programming error in one thread can corrupt data used by other threads.

Process isolation is not absolute: operating systems provide controlled mechanisms for sharing memory and resources.

### 🖆 Communication

Processes often communicate through explicit IPC mechanisms:

* Pipes.
* Named pipes.
* Sockets.
* Message queues.
* Shared memory.

Threads within the same process can communicate through shared variables and data structures.

Shared memory makes communication convenient, but it introduces synchronization requirements.

# 🗁 Process Context and Thread Context

A context is the execution state required for the operating system to manage and resume an execution unit.

### 🖆 Process Context

Process-level state includes:

* Virtual memory mappings.
* Process credentials.
* Resource limits.
* File descriptor table.
* Signal dispositions.
* Process accounting information.
* Process identification information.

### 🖆 Thread Context

Thread-level state includes:

* Program counter.
* CPU registers.
* Stack pointer.
* Thread stack.
* Scheduling information.
* Thread-local storage.
* Thread-specific signal mask.

### 🖆 Context Switching

A context switch occurs when the processor stops executing one thread and starts executing another.

During a switch, the operating system preserves the previous execution state and restores the next thread's state.

```text
Thread A Running
       |
       v
Save Thread A Context
       |
       v
Scheduler Selects Thread B
       |
       v
Restore Thread B Context
       |
       v
Thread B Running
```

Switching between processes may require additional address-space management compared with switching between threads in the same process.

However, thread context switches are not free. They still involve saving and restoring execution state and may incur scheduling, cache, and synchronization costs.

# 🗁 Concurrency and Parallelism

Processes and threads are both used to implement concurrent and parallel applications.

These concepts are related but not interchangeable.

### 🖆 Concurrency

Concurrency means multiple tasks make progress during overlapping periods.

A single CPU core can execute concurrent tasks by switching between them.

Example:

```text
Time ----->

Task A:  Run ---- Wait ---- Run ----
Task B:       Run ---- Wait ---- Run
Task C:            Run ---- Run ----
```

Only one task executes at a time on a single core, but several tasks can make progress through scheduling and interleaving.

### 🖆 Parallelism

Parallelism means multiple tasks execute simultaneously.

A multicore processor can execute different threads on different CPU cores.

```text
CPU Core 1:  Task A =================
CPU Core 2:  Task B =================
CPU Core 3:  Task C =================
CPU Core 4:  Task D =================
```

Parallel execution can improve performance when the workload can be divided into independent tasks.

### 🖆 Concurrency vs Parallelism

| Concurrency | Parallelism |
|---|---|
| Multiple tasks make progress | Multiple tasks execute simultaneously |
| Can occur on one CPU core | Requires multiple execution resources |
| Focuses on task coordination | Focuses on simultaneous execution |
| Useful for I/O and independent workflows | Useful for computational workloads |

A program can be concurrent without being parallel, and parallel execution is a form of concurrent execution.

# 🗁 Threading Models

Operating systems and runtime environments use different models to map application threads to kernel-scheduled execution units.

### 🖆 Many-to-One Model

Multiple user-level threads are mapped to one kernel thread.

```text
User Threads
+------+------+------+
| T1   | T2   | T3   |
+------+------+------+
         |
         v
+---------------------+
| One Kernel Thread   |
+---------------------+
```

Characteristics:

* Thread management can be performed in user space.
* The kernel sees one execution unit.
* A blocking operation may block the entire mapped execution unit.
* True multicore parallelism is unavailable for those user threads.

This model is historically important but is not the usual implementation of modern Linux pthreads.

### 🖆 One-to-One Model

Each user thread maps to an individual kernel thread.

```text
User Threads       Kernel Threads

+------+           +------+
| T1   | --------> | K1   |
+------+           +------+

+------+           +------+
| T2   | --------> | K2   |
+------+           +------+

+------+           +------+
| T3   | --------> | K3   |
+------+           +------+
```

Characteristics:

* Each thread can be scheduled independently by the kernel.
* Threads can execute in parallel on multiple CPU cores.
* Blocking one thread does not necessarily block other threads.
* Large numbers of threads can introduce resource and scheduling overhead.

Linux pthread implementations commonly use a one-to-one mapping.

### 🖆 Many-to-Many Model

Multiple user-level threads are multiplexed over a smaller or dynamically managed set of kernel threads.

```text
User Threads
+------+------+------+------+
| T1   | T2   | T3   | T4   |
+------+------+------+------+
        \      /      \     /
         \    /        \   /
          v  v          v v
+----------------+  +----------------+
| Kernel Thread 1|  | Kernel Thread 2|
+----------------+  +----------------+
```

Characteristics:

* Can support many user-level threads.
* Kernel execution resources can be managed separately.
* Runtime scheduling can reduce some kernel-thread management overhead.
* Implementation is more complex.

# 🗁 Thread Synchronization

Threads within a process share memory, making synchronization essential when multiple threads access shared data.

Without synchronization, concurrent operations can produce unpredictable results.

### 🖆 Race Conditions

A race condition occurs when program behavior depends on the timing or ordering of concurrent operations.

Consider:

```c
int counter = 0;

void *worker(void *argument) {
    for (int i = 0; i < 100000; i++) {
        counter++;
    }

    return NULL;
}
```

If multiple threads execute this function simultaneously, updates to `counter` can be lost.

The increment operation is not necessarily atomic.

### 🖆 Mutexes

A mutex provides mutual exclusion so that only one thread at a time can access a protected critical section.

Example:

```c
#include <stdio.h>
#include <pthread.h>

int counter = 0;

pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;

void *worker(void *argument) {
    for (int i = 0; i < 100000; i++) {
        pthread_mutex_lock(&lock);

        counter++;

        pthread_mutex_unlock(&lock);
    }

    return NULL;
}

int main(void) {
    pthread_t first;
    pthread_t second;

    pthread_create(&first, NULL, worker, NULL);
    pthread_create(&second, NULL, worker, NULL);

    pthread_join(first, NULL);
    pthread_join(second, NULL);

    printf("Counter: %d\n", counter);

    pthread_mutex_destroy(&lock);

    return 0;
}
```

Compile:

```bash
gcc mutex.c -o mutex -pthread
```

The mutex protects the shared counter from concurrent modifications.

### 🖆 Other Synchronization Mechanisms

| Mechanism | Purpose |
|---|---|
| Mutex | Mutual exclusion |
| Semaphore | Controls access using a counter |
| Condition variable | Allows threads to wait for conditions |
| Read-write lock | Supports concurrent readers and exclusive writers |
| Spinlock | Waits actively for a lock |
| Atomic operation | Performs indivisible operations on shared values |
| Barrier | Synchronizes threads at a common point |

Choosing the correct synchronization mechanism depends on the data-sharing pattern and workload.

# 🗁 Process Communication vs Thread Communication

Communication requirements differ depending on whether execution units belong to separate processes or the same process.

### 🖆 Inter-Process Communication

Separate processes commonly use IPC mechanisms.

Examples:

```bash
# Pipe
ps aux | grep nginx

# Named pipe
mkfifo /tmp/example-pipe

# Unix domain socket inspection
ss -x
```

IPC mechanisms may require additional kernel-managed data transfer, synchronization, and permission checks.

### 🖆 Inter-Thread Communication

Threads within the same process can share variables and data structures.

Example:

```c
#include <stdio.h>
#include <pthread.h>

int shared_value = 0;

void *worker(void *argument) {
    shared_value = 100;
    return NULL;
}

int main(void) {
    pthread_t thread;

    pthread_create(&thread, NULL, worker, NULL);
    pthread_join(thread, NULL);

    printf("Shared value: %d\n", shared_value);

    return 0;
}
```

The main thread can access the value modified by the worker thread after synchronization through `pthread_join()`.

### 🖆 Communication Comparison

| Feature | Inter-Process | Inter-Thread |
|---|---|---|
| Memory | Separate by default | Shared |
| Communication | IPC mechanisms | Shared data structures |
| Synchronization | IPC synchronization | Thread synchronization |
| Isolation | Stronger | Weaker |
| Data sharing | Requires explicit mechanism | Direct access to shared memory |

# 🗁 Process and Thread Scheduling

The operating system scheduler decides which eligible execution unit receives CPU time.

Modern operating systems commonly schedule threads rather than treating an entire multithreaded process as one indivisible execution unit.

### 🖆 Scheduling Responsibilities

The scheduler considers factors such as:

* Scheduling policy.
* Priority.
* CPU affinity.
* Execution state.
* Available CPU cores.
* Fairness.
* Real-time constraints.

### 🖆 Linux Scheduling

Linux provides several scheduling policies, including:

* `SCHED_OTHER`
* `SCHED_BATCH`
* `SCHED_IDLE`
* `SCHED_FIFO`
* `SCHED_RR`
* `SCHED_DEADLINE`

Inspect process scheduling information:

```bash
ps -o pid,tid,cls,rtprio,ni,comm -p $$
```

Inspect thread information:

```bash
ps -eLf
```

The output helps identify individual threads and their scheduling-related attributes.

### 🖆 CPU Affinity

CPU affinity restricts where a process or thread may execute.

Example:

```bash
# Display CPU affinity
taskset -p $$
```

Run a program on a selected CPU:

```bash
taskset -c 0,1 ./program
```

CPU affinity can be useful for performance testing and workload placement, although it does not automatically improve performance.

# 🗁 Process and Thread Performance

Choosing between processes and threads requires understanding the workload and resource-sharing requirements.

### 🖆 Process Overhead

Processes generally require resources such as:

* Process metadata.
* Virtual memory management structures.
* File descriptor tables.
* Scheduling information.
* Execution stacks.

Process creation and communication may introduce additional overhead.

Modern operating systems optimize many of these operations through copy-on-write, shared libraries, and efficient IPC mechanisms.

### 🖆 Thread Overhead

Threads generally share process resources and may be cheaper to create than fully independent processes.

However, threads still require:

* Thread control structures.
* Separate execution stacks.
* Scheduling state.
* Synchronization.
* Runtime management.

A large number of threads can increase memory usage and scheduling overhead.

### 🖆 Performance Considerations

| Workload | Potentially Suitable Model |
|---|---|
| Independent services | Multiple processes |
| Shared in-memory data | Multiple threads |
| CPU-intensive parallel work | Threads or processes |
| Isolated application components | Multiple processes |
| Lightweight concurrent I/O | Threads or asynchronous event loops |
| Fault isolation | Multiple processes |
| Shared-memory computation | Multiple threads |

There is no universally faster model. Benchmarking with representative workloads is necessary.

# 🗁 Processes and Threads in Different Operating Systems

Operating systems implement process and thread management differently.

### 🖆 Linux

Linux represents schedulable execution entities using task structures.

The `clone()` mechanism allows selected resources to be shared between execution contexts.

POSIX threads on Linux are commonly implemented using kernel-supported tasks and the Native POSIX Thread Library (NPTL).

Useful commands:

```bash
ps -eLf
top -H
pstree
cat /proc/PID/status
```

### 🖆 Windows

Windows uses processes and threads as separate kernel-managed objects.

A process provides an address space and resource container, while threads represent schedulable execution units.

Common Windows APIs include:

* `CreateProcess()`
* `CreateThread()`
* `WaitForSingleObject()`
* `TerminateProcess()`
* `ExitThread()`

PowerShell examples:

```powershell
# List processes
Get-Process

# Inspect process threads
Get-Process -Id 1234 | Select-Object -ExpandProperty Threads

# Display process information
Get-CimInstance Win32_Process
```

### 🖆 macOS

macOS uses the XNU kernel and provides process and thread management through POSIX, Mach, and higher-level APIs.

Applications commonly use:

* POSIX threads.
* Grand Central Dispatch.
* Foundation concurrency APIs.
* Operation queues.

macOS tools include:

```bash
ps aux
top -o cpu
sample ProcessName
```

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Processes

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

### 🖆 Exercise: Inspect Threads

Execute:

```bash
ps -eLf
```

Choose a process with multiple threads and inspect it:

```bash
ps -T -p PID
```

Replace `PID` with the selected process ID.

Identify:

* Process ID.
* Thread ID.
* Number of threads.
* Thread names.
* Scheduling states.

### 🖆 Exercise: Create Multiple Processes

Create `processes.c`:

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    for (int i = 0; i < 3; i++) {
        pid_t pid = fork();

        if (pid < 0) {
            perror("fork");
            return 1;
        }

        if (pid == 0) {
            printf("Child %d: PID=%d\n", i, getpid());
            return 0;
        }
    }

    for (int i = 0; i < 3; i++) {
        wait(NULL);
    }

    printf("Parent finished.\n");

    return 0;
}
```

Compile and execute:

```bash
gcc processes.c -o processes
./processes
```

Observe how the parent creates multiple child processes.

### 🖆 Exercise: Create Multiple Threads

Create `threads.c`:

```c
#include <stdio.h>
#include <pthread.h>

void *worker(void *argument) {
    int number = *(int *)argument;

    printf("Thread %d: running\n", number);

    return NULL;
}

int main(void) {
    pthread_t threads[3];
    int numbers[3] = {1, 2, 3};

    for (int i = 0; i < 3; i++) {
        int result = pthread_create(
            &threads[i],
            NULL,
            worker,
            &numbers[i]
        );

        if (result != 0) {
            fprintf(stderr, "Thread creation failed: %d\n", result);
            return 1;
        }
    }

    for (int i = 0; i < 3; i++) {
        pthread_join(threads[i], NULL);
    }

    return 0;
}
```

Compile and execute:

```bash
gcc threads.c -o threads -pthread
./threads
```

Observe that multiple threads execute within one process.

### 🖆 Exercise: Compare Process and Thread Resource Usage

Create a small process-based application and a thread-based application.

Measure:

* Startup time.
* Memory consumption.
* CPU utilization.
* Number of execution units.
* Communication overhead.

Useful tools:

```bash
time ./program
/usr/bin/time -v ./program
ps -o pid,ppid,nlwp,%cpu,%mem,cmd -p PID
```

Compare results under the same workload.

### 🖆 Exercise: Investigate Race Conditions

Create a multithreaded program that increments a shared counter without a mutex.

Run it multiple times and observe whether the final result is consistent.

Then protect the shared variable using a mutex and compare the results.

### 🖆 Exercise: Explore CPU Affinity

Inspect the current process affinity:

```bash
taskset -p $$
```

Run a program on a restricted set of CPU cores:

```bash
taskset -c 0 ./program
```

Compare its behavior with unrestricted execution.

# 🗁 Common Misconceptions

### 🖆 A Process Contains Only One Thread

Incorrect. A process can contain multiple threads, each with its own execution context.

### 🖆 Threads Have Completely Separate Memory

Incorrect. Threads in the same process normally share the process address space, although each thread has its own stack and registers.

### 🖆 Processes Cannot Share Memory

Incorrect. Processes can explicitly share memory using mechanisms such as shared memory mappings.

### 🖆 Threads Are Always Faster Than Processes

Incorrect. Threads can reduce some resource-management overhead, but synchronization, contention, and scheduling costs can make a threaded design slower.

### 🖆 Context Switching Only Happens Between Processes

Incorrect. Context switches also occur between threads, including threads belonging to the same process.

### 🖆 Multiple Threads Always Execute in Parallel

Incorrect. Parallel execution requires multiple available execution resources. Multiple threads can also be scheduled concurrently on a single CPU core through interleaving.

### 🖆 A Thread Failure Cannot Affect Other Threads

Incorrect. Threads share process resources. A fatal error in one thread can terminate the entire process.

# 🗁 Knowledge Check

1. What is a process?
2. What is a thread?
3. What is the difference between a program and a process?
4. Why can a process contain multiple threads?
5. Which resources are commonly shared between threads?
6. Why does each thread need its own stack?
7. What is the difference between process isolation and thread isolation?
8. How does Linux create a new process?
9. What is the purpose of `pthread_create()`?
10. What is the difference between concurrency and parallelism?
11. What is a context switch?
12. Why can thread synchronization be necessary?
13. What is a race condition?
14. What is the purpose of a mutex?
15. What is the difference between the one-to-one and many-to-many threading models?
16. Why might a multi-process architecture be preferable for fault isolation?
17. What is CPU affinity?
18. How can Linux administrators inspect individual threads?

# 🗁 Key Takeaways

* A process is an executing program with its own operating system execution environment.
* A thread is an execution unit within a process.
* Processes normally have separate virtual address spaces.
* Threads within a process share memory and many process-level resources.
* Every thread has its own execution state and stack.
* Processes commonly communicate through IPC mechanisms.
* Threads commonly communicate through shared memory.
* Shared memory requires appropriate synchronization.
* Concurrency and parallelism are related but different concepts.
* Operating systems schedule threads as execution units.
* Processes offer stronger isolation, while threads provide convenient shared-memory concurrency.
* The appropriate model depends on application requirements, performance characteristics, and fault-isolation needs.

# 🗁 Further Reading

* [Linux man-pages: fork(2)](https://man7.org/linux/man-pages/man2/fork.2.html)
* [Linux man-pages: clone(2)](https://man7.org/linux/man-pages/man2/clone.2.html)
* [Linux man-pages: pthread_create(3)](https://man7.org/linux/man-pages/man3/pthread_create.3.html)
* [Linux man-pages: pthread_mutex_lock(3)](https://man7.org/linux/man-pages/man3/pthread_mutex_lock.3.html)
* [Linux Kernel Scheduler Documentation](https://docs.kernel.org/scheduler/)
* [The Open Group: POSIX Threads](https://pubs.opengroup.org/onlinepubs/9799919799/)
* [Microsoft: Processes and Threads](https://learn.microsoft.com/en-us/windows/win32/procthread/processes-and-threads)
* [OSTEP: Operating Systems Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
