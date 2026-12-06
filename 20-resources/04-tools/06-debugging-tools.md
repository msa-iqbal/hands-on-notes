# Debugging Tools

Debugging tools help developers identify, investigate, isolate, and fix errors in software applications and systems.

They provide capabilities for inspecting program execution, examining variables, analyzing application logs, tracing requests, diagnosing network problems, detecting memory issues, and understanding unexpected behavior.

Effective debugging is an essential software engineering skill. It helps developers reduce troubleshooting time, improve application reliability, and prevent recurring defects.

# 🗁 What Are Debugging Tools?

Debugging tools are software applications, utilities, and development environment features used to investigate problems in software.

They help developers understand:

* Why an application crashes.
* Where an error occurs.
* How a variable changes during execution.
* Which function or module causes unexpected behavior.
* Why an API request fails.
* How application components communicate.
* Whether memory or CPU usage is abnormal.
* Why a database query produces unexpected results.
* How concurrent operations interact.
* Whether a problem originates in the application, operating system, or infrastructure.

# 🗁 Debugging Tool Categories

| Category | Purpose | Examples |
|---|---|---|
| IDE debuggers | Inspect application execution | VS Code Debugger, IntelliJ Debugger |
| Browser debugging tools | Inspect frontend applications | Chrome DevTools, Firefox DevTools |
| Command-line debuggers | Debug programs from terminals | GDB, LLDB |
| Runtime debugging tools | Inspect language-specific execution | Python pdb, Node.js Inspector |
| Logging tools | Collect and inspect application logs | journalctl, Loguru |
| Network debugging tools | Inspect network traffic and connectivity | Wireshark, tcpdump |
| API debugging tools | Inspect HTTP requests and responses | Postman, Insomnia |
| Memory debugging tools | Detect memory errors and leaks | Valgrind, AddressSanitizer |
| Performance profilers | Identify performance bottlenecks | perf, py-spy |
| Distributed tracing tools | Follow requests across services | Jaeger, Zipkin |
| Container debugging tools | Investigate container problems | docker logs, kubectl logs |
| Crash analysis tools | Inspect application crashes and dumps | WinDbg, coredumpctl |

# 🗁 Integrated Development Environment Debuggers

IDE debuggers allow developers to pause application execution, inspect program state, evaluate expressions, and follow the execution flow.

### 🖆 Visual Studio Code Debugger

Visual Studio Code includes debugging support through built-in functionality and language extensions.

Features:

* Breakpoints.
* Conditional breakpoints.
* Step over, step into, and step out.
* Variable inspection.
* Watch expressions.
* Call stack inspection.
* Debug console.
* Exception breakpoints.
* Launch and attach configurations.
* Remote debugging support through suitable extensions and configurations.

Common debugging actions:

| Action | Purpose |
|---|---|
| Continue | Resume execution |
| Pause | Suspend running execution |
| Step Over | Execute the current line without entering function calls |
| Step Into | Enter a function call |
| Step Out | Finish the current function and return to its caller |
| Restart | Restart the debugging session |
| Stop | End the debugging session |

Example Python debugging configuration:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: Current File",
            "type": "debugpy",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal"
        }
    ]
}
```

Official documentation: <https://code.visualstudio.com/docs/debugtest/debugging>

### 🖆 IntelliJ IDEA Debugger

IntelliJ IDEA provides debugging capabilities for Java, Kotlin, and other supported languages and frameworks.

Features:

* Line breakpoints.
* Method breakpoints.
* Field watchpoints.
* Variable inspection.
* Expression evaluation.
* Call stack navigation.
* Exception breakpoints.
* Remote JVM debugging.
* Thread inspection.
* Smart stepping.

Useful shortcuts vary by operating system and keymap. Learn the debugger controls configured in the IDE.

Official documentation: <https://www.jetbrains.com/help/idea/debugging-code.html>

### 🖆 Visual Studio Debugger

Visual Studio provides an integrated debugger primarily used for .NET, C++, and Windows application development.

Features:

* Breakpoints and conditional breakpoints.
* Data breakpoints.
* Watch and Locals windows.
* Call Stack window.
* Immediate window.
* Exception settings.
* Memory inspection.
* Diagnostic tools.
* Remote debugging.
* Dump file analysis.

Official documentation: <https://learn.microsoft.com/en-us/visualstudio/debugger/>

### 🖆 Eclipse Debugger

Eclipse IDE includes debugging support for Java and other supported development environments.

Features:

* Breakpoints.
* Step execution.
* Variable inspection.
* Expressions.
* Call stack navigation.
* Thread inspection.
* Debug perspective.
* Remote debugging.

Official website: <https://eclipseide.org/>

# 🗁 Browser Developer Tools

Browser developer tools are essential for frontend development and debugging web applications.

They help developers inspect HTML, CSS, JavaScript, network requests, browser storage, and runtime errors.

### 🖆 Chrome DevTools

Chrome DevTools is a collection of browser development and debugging tools.

Features:

* Elements inspection.
* CSS debugging.
* JavaScript debugging.
* Network request inspection.
* Console error analysis.
* Application storage inspection.
* Performance profiling.
* Memory profiling.
* Lighthouse audits.
* Device emulation.
* Accessibility inspection.

Important panels:

| Panel | Purpose |
|---|---|
| Elements | Inspect and modify the DOM and CSS |
| Console | Execute JavaScript and inspect errors |
| Sources | Debug JavaScript execution |
| Network | Inspect HTTP requests and responses |
| Performance | Analyze runtime performance |
| Memory | Investigate memory allocation and leaks |
| Application | Inspect storage, cookies, and service workers |
| Security | Inspect connection security information |
| Lighthouse | Audit performance and other quality metrics |

Useful browser shortcuts:

* Open DevTools: `F12` or `Ctrl + Shift + I` on supported systems.
* Open Console: `Ctrl + Shift + J` on supported systems.
* Inspect an element: `Ctrl + Shift + C` on supported systems.

Official documentation: <https://developer.chrome.com/docs/devtools/>

### 🖆 Firefox Developer Tools

Firefox Developer Tools provide debugging and inspection capabilities for web applications.

Features:

* Inspector.
* Web Console.
* JavaScript Debugger.
* Network Monitor.
* Performance tools.
* Memory tools.
* Storage Inspector.
* Accessibility Inspector.
* Responsive Design Mode.

Official documentation: <https://firefox-source-docs.mozilla.org/devtools-user/>

### 🖆 Safari Web Inspector

Safari Web Inspector provides debugging tools for web applications running in Safari and supported Apple platforms.

Features:

* DOM inspection.
* CSS debugging.
* JavaScript debugging.
* Network analysis.
* Timeline inspection.
* Storage inspection.
* Responsive design testing.

Official documentation: <https://developer.apple.com/documentation/safari-developer-tools>

### 🖆 React Developer Tools

React Developer Tools is a browser extension for inspecting React component trees and application state.

Features:

* Component hierarchy inspection.
* Props inspection.
* State inspection.
* Context inspection.
* Component profiling.
* Render performance analysis.
* Hooks inspection.

Official repository: <https://github.com/facebook/react/tree/main/packages/react-devtools>

### 🖆 Redux DevTools

Redux DevTools helps developers inspect and debug Redux state management.

Features:

* Action history.
* State inspection.
* Action replay.
* Time-travel debugging.
* State diff inspection.
* Middleware integration.

Official repository: <https://github.com/reduxjs/redux-devtools>

### 🖆 Vue DevTools

Vue DevTools provides debugging and inspection capabilities for Vue applications.

Features:

* Component inspection.
* Reactive state inspection.
* Event tracking.
* Pinia store inspection.
* Performance analysis.
* Component hierarchy visualization.

Official website: <https://devtools.vuejs.org/>

# 🗁 Command-Line Debuggers

Command-line debuggers allow developers to inspect program execution without relying on graphical IDE interfaces.

### 🖆 GDB

GDB is the GNU Project Debugger. It supports debugging programs written in languages such as C and C++.

Compile a C program with debugging symbols:

```bash
gcc -g main.c -o main
```

Start GDB:

```bash
gdb ./main
```

Set a breakpoint:

```gdb
break main
```

Run the program:

```gdb
run
```

Execute the next line:

```gdb
next
```

Step into a function:

```gdb
step
```

Continue execution:

```gdb
continue
```

Inspect variables:

```gdb
print variable_name
```

Display the call stack:

```gdb
backtrace
```

List source code:

```gdb
list
```

Exit:

```gdb
quit
```

Important GDB capabilities:

* Breakpoint management.
* Variable inspection.
* Memory examination.
* Register inspection.
* Stack tracing.
* Thread debugging.
* Core dump analysis.
* Remote debugging.

Official documentation: <https://sourceware.org/gdb/documentation/>

### 🖆 LLDB

LLDB is the debugger from the LLVM project.

It is commonly used for C, C++, Objective-C, Swift, and other supported languages.

Start LLDB:

```bash
lldb ./program
```

Set a breakpoint:

```lldb
breakpoint set --name main
```

Run the program:

```lldb
run
```

Step over:

```lldb
next
```

Step into:

```lldb
step
```

Continue execution:

```lldb
continue
```

Inspect a variable:

```lldb
frame variable
```

Display the backtrace:

```lldb
bt
```

Official documentation: <https://lldb.llvm.org/>

### 🖆 WinDbg

WinDbg is Microsoft's debugger for Windows applications and operating system troubleshooting.

Features:

* User-mode debugging.
* Kernel-mode debugging.
* Crash dump analysis.
* Memory inspection.
* Symbol loading.
* Thread and process inspection.
* Extension support.
* Windows debugging commands.

It is especially useful for investigating Windows crashes, blue screen errors, and low-level system problems.

Official documentation: <https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/>

# 🗁 Python Debugging Tools

Python provides several debugging utilities for investigating application behavior and runtime problems.

### 🖆 pdb

`pdb` is Python's built-in interactive debugger.

Start a script with the debugger:

```bash
python -m pdb main.py
```

Insert a breakpoint in code:

```python
breakpoint()
```

Example:

```python
def calculate_total(price, quantity):
    subtotal = price * quantity
    tax = subtotal * 0.10
    total = subtotal + tax

    breakpoint()

    return total


result = calculate_total(100, 3)
print(result)
```

Useful commands:

| Command | Purpose |
|---|---|
| `n` | Execute the next line |
| `s` | Step into a function |
| `c` | Continue execution |
| `l` | List source code |
| `p expression` | Evaluate and print an expression |
| `b` | Set a breakpoint |
| `w` | Display the stack trace |
| `q` | Quit the debugger |

Official documentation: <https://docs.python.org/3/library/pdb.html>

### 🖆 debugpy

`debugpy` enables debugging of Python applications, including remote debugging and integration with Visual Studio Code.

Install:

```bash
pip install debugpy
```

Start a debug server:

```bash
python -m debugpy \
    --listen 5678 \
    --wait-for-client \
    main.py
```

A compatible debugger can attach to the configured endpoint.

Features:

* IDE integration.
* Remote debugging.
* Breakpoint support.
* Variable inspection.
* Debugging of running Python processes.

Official repository: <https://github.com/microsoft/debugpy>

### 🖆 PyCharm Debugger

PyCharm provides a graphical debugger for Python applications.

Features:

* Breakpoints.
* Variable inspection.
* Expression evaluation.
* Call stack inspection.
* Conditional breakpoints.
* Exception breakpoints.
* Remote debugging.
* Django and other framework debugging support.

Official documentation: <https://www.jetbrains.com/help/pycharm/debugging-code.html>

### 🖆 ipdb

`ipdb` provides an enhanced interactive debugging experience based on Python's debugger.

Install:

```bash
pip install ipdb
```

Use:

```python
import ipdb

ipdb.set_trace()
```

Features:

* Interactive debugging.
* Syntax highlighting in supported terminals.
* Tab completion.
* Inspection of local variables.
* Stack navigation.

Official repository: <https://github.com/gotcha/ipdb>

# 🗁 JavaScript and Node.js Debugging Tools

JavaScript debugging tools help developers investigate frontend and backend JavaScript applications.

### 🖆 Node.js Inspector

Node.js includes an inspector interface that allows compatible debugging clients to inspect JavaScript execution.

Start an application with debugging enabled:

```bash
node --inspect app.js
```

Wait for a debugger to attach before execution:

```bash
node --inspect-brk app.js
```

Features:

* Breakpoints.
* Variable inspection.
* Call stack navigation.
* Runtime evaluation.
* CPU profiling.
* Heap snapshots.
* Integration with Chrome DevTools and IDEs.

Official documentation: <https://nodejs.org/api/inspector.html>

### 🖆 Chrome DevTools for Node.js

Chrome DevTools can connect to a Node.js process started with the inspector enabled.

Typical workflow:

1. Start Node.js with `--inspect`.
2. Open Chrome DevTools or the dedicated inspection interface.
3. Connect to the Node.js debugging target.
4. Set breakpoints in source files.
5. Inspect variables and execution state.
6. Analyze performance when required.

Official documentation: <https://nodejs.org/en/learn/getting-started/debugging>

### 🖆 ndb

`ndb` is a Node.js debugging utility that integrates Chrome DevTools into the debugging workflow.

Features:

* JavaScript debugging.
* Breakpoints.
* Variable inspection.
* Source map support.
* Node.js runtime inspection.

Official repository: <https://github.com/GoogleChromeLabs/ndb>

### 🖆 React Native Debugging

React Native provides debugging capabilities for mobile applications using JavaScript or TypeScript.

Common debugging options include:

* React Native DevTools.
* Log inspection.
* JavaScript breakpoints.
* Component inspection.
* Network inspection.
* Native Android and iOS debugging tools.

Official documentation: <https://reactnative.dev/docs/react-native-devtools>

# 🗁 Logging and Log Inspection Tools

Logs provide a chronological record of application and system events.

They help developers investigate failures that may not be reproducible during interactive debugging.

### 🖆 journalctl

`journalctl` is the command-line utility for inspecting logs collected by systemd's journal.

View all available journal entries:

```bash
journalctl
```

View recent entries:

```bash
journalctl -n 100
```

Follow new log entries:

```bash
journalctl -f
```

View logs from a service:

```bash
journalctl -u nginx
```

View logs since a specific time:

```bash
journalctl --since "1 hour ago"
```

View logs for the current boot:

```bash
journalctl -b
```

Show only errors:

```bash
journalctl -p err
```

Official documentation: <https://www.freedesktop.org/software/systemd/man/latest/journalctl.html>

### 🖆 Loguru

Loguru is a Python logging library that provides a convenient logging interface.

Install:

```bash
pip install loguru
```

Example:

```python
from loguru import logger

logger.debug("Debugging application")
logger.info("Application started")
logger.warning("Resource usage is high")
logger.error("Database connection failed")
```

Features:

* Structured logging support.
* Log rotation.
* Log retention.
* Exception tracking.
* Custom formatting.
* Multiple output destinations.

Official website: <https://loguru.readthedocs.io/>

### 🖆 Python Logging

Python includes a built-in logging module.

Example:

```python
import logging

logging.basicConfig(
    level=logging.DEBUG,
    format="%(asctime)s %(levelname)s %(message)s"
)

logging.debug("Debug message")
logging.info("Application started")
logging.warning("Warning message")
logging.error("An error occurred")
```

Official documentation: <https://docs.python.org/3/library/logging.html>

### 🖆 Go slog

Go provides the standard `log/slog` package for structured logging.

Example:

```go
package main

import (
    "log/slog"
    "os"
)

func main() {
    logger := slog.New(
        slog.NewJSONHandler(os.Stdout, nil),
    )

    logger.Info(
        "Application started",
        "environment", "development",
    )

    logger.Error(
        "Database connection failed",
        "host", "localhost",
    )
}
```

Official documentation: <https://pkg.go.dev/log/slog>

### 🖆 Log Management Platforms

| Tool | Purpose |
|---|---|
| Grafana Loki | Log aggregation and querying |
| Elastic Stack | Log ingestion, search, and analysis |
| Graylog | Centralized log management |
| Splunk | Enterprise log analysis and observability |
| Fluent Bit | Lightweight log collection and forwarding |
| Vector | Log and telemetry processing |
| OpenSearch | Search and analytics for operational data |

Official resources:

* Grafana Loki: <https://grafana.com/oss/loki/>
* Elastic Stack: <https://www.elastic.co/elastic-stack>
* Graylog: <https://graylog.org/>
* Splunk: <https://www.splunk.com/>
* Fluent Bit: <https://fluentbit.io/>
* Vector: <https://vector.dev/>
* OpenSearch: <https://opensearch.org/>

# 🗁 Network Debugging Tools

Network debugging tools help identify connectivity problems, inspect packets, analyze protocols, and investigate communication failures.

### 🖆 Wireshark

Wireshark is a network protocol analyzer that captures and inspects network traffic.

Features:

* Live packet capture.
* Protocol decoding.
* Packet filtering.
* TCP stream analysis.
* DNS inspection.
* HTTP traffic analysis.
* Network troubleshooting.
* Packet export.

Useful display filters:

```text
ip.addr == 192.168.1.10
```

```text
tcp.port == 443
```

```text
dns
```

```text
http
```

```text
tcp.flags.syn == 1
```

Official website: <https://www.wireshark.org/>

### 🖆 tcpdump

`tcpdump` is a command-line packet analyzer commonly used on Linux and Unix-like systems.

Capture packets on an interface:

```bash
sudo tcpdump -i eth0
```

Capture traffic for a specific host:

```bash
sudo tcpdump host 192.168.1.10
```

Capture traffic on a specific port:

```bash
sudo tcpdump port 443
```

Save packets to a file:

```bash
sudo tcpdump -i eth0 -w capture.pcap
```

Read a capture file:

```bash
tcpdump -r capture.pcap
```

Official website: <https://www.tcpdump.org/>

### 🖆 ping

`ping` tests basic IP connectivity and measures round-trip response time.

Example:

```bash
ping 8.8.8.8
```

Limit the number of packets on Linux:

```bash
ping -c 4 8.8.8.8
```

Useful for identifying:

* Basic network reachability.
* Packet loss.
* Round-trip latency.
* Potential connectivity interruptions.

Official documentation: <https://man7.org/linux/man-pages/man8/ping.8.html>

### 🖆 traceroute and tracepath

These tools help identify the network path between a host and a destination.

Using traceroute:

```bash
traceroute example.com
```

Using tracepath on Linux:

```bash
tracepath example.com
```

They can help investigate routing problems and identify where packets stop receiving responses.

Official documentation:

* traceroute: <https://man7.org/linux/man-pages/man8/traceroute.8.html>
* tracepath: <https://man7.org/linux/man-pages/man8/tracepath.8.html>

### 🖆 mtr

MTR combines continuous ping and route tracing.

Example:

```bash
mtr example.com
```

Report mode:

```bash
mtr -r -c 10 example.com
```

Features:

* Continuous route analysis.
* Packet loss measurement.
* Latency measurement.
* Intermediate hop inspection.

Official repository: <https://github.com/traviscross/mtr>

### 🖆 curl

`curl` is a command-line utility for transferring data using URLs and supported network protocols.

Check HTTP response headers:

```bash
curl -I https://example.com
```

Show detailed connection information:

```bash
curl -v https://example.com
```

Inspect response headers and body:

```bash
curl -i https://example.com
```

Test a specific HTTP method:

```bash
curl -X POST https://api.example.com/users \
    -H "Content-Type: application/json" \
    -d '{"name":"John"}'
```

Official documentation: <https://curl.se/docs/>

# 🗁 API and HTTP Debugging Tools

API debugging tools help developers investigate request failures, authentication issues, response formats, headers, and server behavior.

### 🖆 Postman

Postman is an API development and testing platform.

Features:

* HTTP request construction.
* Environment variables.
* Authentication testing.
* Request collections.
* Automated tests.
* API documentation.
* Mock servers.
* Request history.

Official website: <https://www.postman.com/>

### 🖆 Insomnia

Insomnia is an API client used for testing and debugging HTTP and other supported API protocols.

Features:

* REST API requests.
* GraphQL support.
* Environment variables.
* Authentication configuration.
* Request collections.
* API testing workflows.

Official website: <https://insomnia.rest/>

### 🖆 Bruno

Bruno is an open-source API client that stores API collections as files on disk.

Features:

* REST and GraphQL requests.
* Environment management.
* Script-based testing.
* Git-friendly collection storage.
* Local-first workflow.

Official website: <https://www.usebruno.com/>

### 🖆 HTTPie

HTTPie provides a human-friendly command-line interface for HTTP requests.

Example:

```bash
http GET https://api.example.com/users
```

POST request:

```bash
http POST https://api.example.com/users \
    name=John \
    email=john@example.com
```

Official website: <https://httpie.io/>

# 🗁 Memory Debugging Tools

Memory debugging tools help identify memory leaks, invalid memory access, buffer overflows, and memory allocation problems.

### 🖆 Valgrind

Valgrind is a framework for dynamic binary analysis.

Its Memcheck tool detects memory-related problems in native applications.

Compile with debugging symbols:

```bash
gcc -g -O0 main.c -o main
```

Run Memcheck:

```bash
valgrind --leak-check=full ./main
```

Features:

* Memory leak detection.
* Invalid memory reads.
* Invalid memory writes.
* Use of uninitialized memory.
* Memory allocation analysis.

Official website: <https://valgrind.org/>

### 🖆 AddressSanitizer

AddressSanitizer is a compiler instrumentation tool for detecting memory errors.

Compile a C or C++ program:

```bash
gcc -g -fsanitize=address -fno-omit-frame-pointer \
    main.c -o main
```

Run the program:

```bash
./main
```

It can detect:

* Heap buffer overflows.
* Stack buffer overflows.
* Global buffer overflows.
* Use-after-free errors.
* Double-free errors.
* Some memory leak problems when supported by the runtime configuration.

Official documentation: <https://clang.llvm.org/docs/AddressSanitizer.html>

### 🖆 LeakSanitizer

LeakSanitizer detects memory leaks in supported native applications.

Example:

```bash
gcc -g -fsanitize=leak main.c -o main
```

Run:

```bash
./main
```

Official documentation: <https://clang.llvm.org/docs/LeakSanitizer.html>

### 🖆 Heaptrack

Heaptrack is a heap memory profiler for Linux applications.

Features:

* Memory allocation tracking.
* Heap usage analysis.
* Allocation hotspot identification.
* Memory leak investigation.
* Allocation call stack analysis.

Official repository: <https://github.com/KDE/heaptrack>

# 🗁 Performance Profiling Tools

Profiling tools help identify CPU bottlenecks, slow functions, excessive memory usage, and inefficient execution paths.

### 🖆 Linux perf

`perf` is a Linux performance analysis tool.

Record performance data:

```bash
perf record ./application
```

Inspect the collected profile:

```bash
perf report
```

Monitor a running process:

```bash
sudo perf top -p 1234
```

Features:

* CPU profiling.
* Hardware performance counters.
* Software event monitoring.
* Call graph analysis.
* Scheduling analysis.
* Performance hotspot identification.

Official documentation: <https://perf.wiki.kernel.org/>

### 🖆 cProfile

`cProfile` is Python's built-in deterministic profiler.

Profile a Python script:

```bash
python -m cProfile main.py
```

Save profiling results:

```bash
python -m cProfile -o profile.stats main.py
```

Features:

* Function call statistics.
* Execution time analysis.
* Call count measurement.
* Function-level performance investigation.

Official documentation: <https://docs.python.org/3/library/profile.html>

### 🖆 py-spy

`py-spy` is a sampling profiler for Python applications.

Install:

```bash
pip install py-spy
```

Profile a script:

```bash
py-spy record -o profile.svg -- python main.py
```

Inspect a running process:

```bash
py-spy top --pid 1234
```

Features:

* Low-overhead sampling.
* Running process profiling.
* Flame graph generation.
* Thread inspection.
* Production-oriented profiling workflows.

Official repository: <https://github.com/benfred/py-spy>

### 🖆 Go pprof

Go includes profiling support through the `runtime/pprof` package and the `net/http/pprof` package.

Features:

* CPU profiling.
* Heap profiling.
* Goroutine inspection.
* Block profiling.
* Mutex profiling.
* Allocation analysis.

Official documentation: <https://go.dev/doc/diagnostics>

### 🖆 dotTrace and dotMemory

JetBrains provides profiling tools for .NET applications.

| Tool | Purpose |
|---|---|
| dotTrace | CPU and performance profiling |
| dotMemory | Memory profiling and leak investigation |

Official website: <https://www.jetbrains.com/dotnet/>

# 🗁 Distributed Tracing and Observability Tools

Distributed tracing helps developers follow a request as it moves through multiple services and infrastructure components.

It is especially useful in microservices and distributed systems.

### 🖆 OpenTelemetry

OpenTelemetry is an open-source observability framework for collecting and exporting telemetry data.

It supports:

* Distributed traces.
* Metrics.
* Logs.
* Context propagation.
* Instrumentation libraries.
* Collector-based telemetry processing.

Official website: <https://opentelemetry.io/>

### 🖆 Jaeger

Jaeger is a distributed tracing platform for monitoring and troubleshooting service interactions.

Features:

* Trace collection.
* Trace visualization.
* Service dependency analysis.
* Latency investigation.
* Span inspection.
* Integration with OpenTelemetry.

Official website: <https://www.jaegertracing.io/>

### 🖆 Zipkin

Zipkin is a distributed tracing system for collecting and visualizing trace data.

Features:

* Trace collection.
* Request latency analysis.
* Service dependency visualization.
* Trace search.
* Integration with distributed applications.

Official website: <https://zipkin.io/>

### 🖆 Grafana Tempo

Grafana Tempo is a distributed tracing backend designed to store and query trace data.

Features:

* Distributed trace storage.
* Trace search and retrieval.
* Grafana integration.
* OpenTelemetry compatibility.
* Correlation with metrics and logs.

Official website: <https://grafana.com/oss/tempo/>

# 🗁 Container and Kubernetes Debugging Tools

Containerized applications introduce additional debugging requirements involving container processes, networks, storage, resource limits, and orchestration.

### 🖆 Docker Debugging Commands

View running containers:

```bash
docker ps
```

View all containers:

```bash
docker ps -a
```

Inspect container configuration:

```bash
docker inspect container_name
```

View container logs:

```bash
docker logs container_name
```

Follow logs:

```bash
docker logs -f container_name
```

Open an interactive shell:

```bash
docker exec -it container_name sh
```

Inspect resource usage:

```bash
docker stats
```

Inspect container processes:

```bash
docker top container_name
```

These commands help investigate startup failures, application errors, resource consumption, and runtime configuration problems.

Official documentation: <https://docs.docker.com/reference/cli/docker/>

### 🖆 Docker Desktop

Docker Desktop provides a graphical interface for managing and troubleshooting containers, images, volumes, and networks.

Features:

* Container inspection.
* Log viewing.
* Resource monitoring.
* Container terminal access.
* Image and volume management.
* Docker Compose application management.

Official website: <https://www.docker.com/products/docker-desktop/>

### 🖆 kubectl

`kubectl` is the command-line client for managing and debugging Kubernetes clusters.

List pods:

```bash
kubectl get pods
```

Describe a pod:

```bash
kubectl describe pod my-pod
```

View pod logs:

```bash
kubectl logs my-pod
```

Follow pod logs:

```bash
kubectl logs -f my-pod
```

Inspect logs from a previous container instance:

```bash
kubectl logs my-pod --previous
```

Execute a command inside a container:

```bash
kubectl exec -it my-pod -- sh
```

Inspect events:

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

Check resource usage when the metrics pipeline is available:

```bash
kubectl top pods
```

Official documentation: <https://kubernetes.io/docs/reference/kubectl/>

### 🖆 k9s

k9s is a terminal-based user interface for interacting with Kubernetes clusters.

Features:

* Pod inspection.
* Resource monitoring.
* Log viewing.
* Container shell access.
* Kubernetes resource navigation.
* Context and namespace management.

Official repository: <https://github.com/derailed/k9s>

### 🖆 stern

Stern is a command-line utility for tailing logs from multiple Kubernetes pods.

Example:

```bash
stern my-app
```

Filter by namespace:

```bash
stern my-app -n production
```

It is useful when an application consists of multiple pods and centralized log inspection is needed.

Official repository: <https://github.com/stern/stern>

# 🗁 Operating System Debugging Tools

Operating system utilities help investigate processes, services, resource usage, kernel messages, and hardware-related problems.

### 🖆 Linux Process Inspection

List processes:

```bash
ps aux
```

Monitor processes interactively:

```bash
top
```

Use an enhanced process monitor:

```bash
htop
```

Inspect a process:

```bash
ps -p 1234 -o pid,ppid,stat,%cpu,%mem,cmd
```

Find a process using a port:

```bash
sudo lsof -i :8080
```

### 🖆 strace

`strace` traces system calls and signals made by a Linux process.

Trace a program:

```bash
strace ./application
```

Trace an existing process:

```bash
sudo strace -p 1234
```

Save trace output:

```bash
strace -o trace.log ./application
```

Trace selected system calls:

```bash
strace -e trace=openat,read,write ./application
```

It is useful for diagnosing:

* Missing files.
* Permission errors.
* Failed system calls.
* Unexpected process behavior.
* File and network access problems.

Official documentation: <https://strace.io/>

### 🖆 ltrace

`ltrace` traces calls to dynamic library functions made by a program.

Example:

```bash
ltrace ./application
```

It can help investigate interactions with shared libraries and library-level function calls.

Official repository: <https://github.com/dkogan/ltrace>

### 🖆 dmesg

`dmesg` displays messages from the Linux kernel ring buffer.

View kernel messages:

```bash
dmesg
```

Show recent messages:

```bash
dmesg --ctime | tail -n 50
```

Follow kernel messages where supported:

```bash
sudo dmesg --follow
```

It is useful for investigating hardware detection, driver problems, kernel warnings, and device errors.

Official documentation: <https://man7.org/linux/man-pages/man1/dmesg.1.html>

### 🖆 systemctl

`systemctl` manages and inspects systemd services and units.

Check service status:

```bash
systemctl status nginx
```

Start a service:

```bash
sudo systemctl start nginx
```

Restart a service:

```bash
sudo systemctl restart nginx
```

Inspect failed units:

```bash
systemctl --failed
```

Combine service inspection with `journalctl` to investigate service failures.

Official documentation: <https://www.freedesktop.org/software/systemd/man/latest/systemctl.html>

# 🗁 Crash and Core Dump Analysis

Crash analysis tools help investigate application failures using crash reports, core dumps, and debugging symbols.

### 🖆 coredumpctl

`coredumpctl` retrieves and processes core dump information collected by systemd.

List available core dumps:

```bash
coredumpctl list
```

Show details for a process:

```bash
coredumpctl info application
```

Open a core dump in GDB:

```bash
coredumpctl debug application
```

Official documentation: <https://www.freedesktop.org/software/systemd/man/latest/coredumpctl.html>

### 🖆 Core Dumps with GDB

A core dump captures information about a process at the time of a crash.

Open a core dump:

```bash
gdb ./application core
```

Inspect the stack:

```gdb
backtrace
```

Inspect all thread backtraces:

```gdb
thread apply all backtrace
```

Inspect local variables:

```gdb
info locals
```

Core dump analysis is particularly useful for investigating crashes that occur outside an interactive debugging session.

### 🖆 Sentry

Sentry is an application monitoring platform that helps developers identify and investigate errors and performance issues.

Features:

* Exception tracking.
* Stack trace collection.
* Error grouping.
* Release tracking.
* Performance monitoring.
* Distributed tracing.
* User-impact analysis.

Official website: <https://sentry.io/>

### 🖆 Firebase Crashlytics

Firebase Crashlytics provides crash reporting for supported mobile and application environments.

Features:

* Crash reports.
* Non-fatal error reporting.
* Stack traces.
* Crash grouping.
* Release monitoring.
* Stability insights.

Official website: <https://firebase.google.com/products/crashlytics>

# 🗁 Debugging Workflow

A structured debugging workflow helps developers identify root causes instead of relying on random code changes.

```mermaid
flowchart TD
    START["Observe Unexpected Behavior"]
    REPRODUCE["Reproduce the Problem"]
    COLLECT["Collect Logs, Errors, and Context"]
    CLASSIFY["Classify the Problem"]
    HYPOTHESIS["Form a Root Cause Hypothesis"]
    INVESTIGATE["Inspect Code and Runtime State"]
    ROOT{"Root Cause Identified?"}
    MORE["Collect More Evidence"]
    FIX["Implement a Targeted Fix"]
    TEST["Run Relevant Tests"]
    VALIDATE{"Problem Resolved?"}
    REVISE["Revise the Hypothesis or Fix"]
    DOCUMENT["Document Root Cause and Solution"]
    PREVENT["Add Regression Prevention"]

    START --> REPRODUCE
    REPRODUCE --> COLLECT
    COLLECT --> CLASSIFY
    CLASSIFY --> HYPOTHESIS
    HYPOTHESIS --> INVESTIGATE
    INVESTIGATE --> ROOT
    ROOT -->|"No"| MORE
    MORE --> INVESTIGATE
    ROOT -->|"Yes"| FIX
    FIX --> TEST
    TEST --> VALIDATE
    VALIDATE -->|"No"| REVISE
    REVISE --> INVESTIGATE
    VALIDATE -->|"Yes"| DOCUMENT
    DOCUMENT --> PREVENT
```

# 🗁 Common Debugging Techniques

### 🖆 Breakpoint Debugging

A breakpoint pauses program execution at a selected line.

It allows developers to inspect variables and understand the execution state.

Use breakpoints when:

* A function produces unexpected output.
* A variable changes unexpectedly.
* A particular branch is not executed.
* An exception occurs in a specific code path.

### 🖆 Conditional Breakpoints

A conditional breakpoint pauses execution only when a specified expression evaluates to true.

Example condition:

```python
user_id == 100
```

Conditional breakpoints are useful when debugging loops, large datasets, or complex application workflows.

### 🖆 Watch Expressions

Watch expressions continuously evaluate selected expressions while the debugger is paused.

Example:

```javascript
cart.total
```

They help developers monitor important values without repeatedly entering expressions manually.

### 🖆 Stack Trace Analysis

A stack trace shows the sequence of function calls leading to an error or current execution point.

Example:

```text
Traceback (most recent call last):
  File "main.py", line 12, in <module>
    result = calculate_total(100, 0)
  File "main.py", line 5, in calculate_total
    return price / quantity
ZeroDivisionError: division by zero
```

A stack trace helps identify:

* The exception type.
* The failing source file.
* The relevant line number.
* The sequence of function calls.
* The origin of the failure.

### 🖆 Logging-Based Debugging

Logging records important application events during execution.

Example:

```python
import logging

logging.basicConfig(level=logging.DEBUG)

def calculate_total(price, quantity):
    logging.debug("Price: %s", price)
    logging.debug("Quantity: %s", quantity)

    return price * quantity
```

Use meaningful log levels:

| Level | Purpose |
|---|---|
| DEBUG | Detailed diagnostic information |
| INFO | Normal application events |
| WARNING | Unexpected conditions that do not stop execution |
| ERROR | Operations that failed |
| CRITICAL | Severe failures affecting application operation |

Avoid logging passwords, access tokens, private keys, or sensitive personal information.

### 🖆 Binary Search Debugging

Binary search debugging narrows down the location of a problem by repeatedly dividing the suspected code range.

It is useful when:

* A large change introduced a regression.
* A problem occurs somewhere in a long execution sequence.
* A particular commit introduced unexpected behavior.

Git bisect can automate the process of finding a problematic commit.

```bash
git bisect start
git bisect bad
git bisect good <known-good-commit>
```

After testing each selected commit, mark it:

```bash
git bisect good
```

or:

```bash
git bisect bad
```

Finish the investigation:

```bash
git bisect reset
```

Official documentation: <https://git-scm.com/docs/git-bisect>

# 🗁 Debugging Best Practices

* Reproduce the issue before changing code.
* Read error messages and stack traces carefully.
* Identify the affected component and execution path.
* Collect relevant logs and runtime information.
* Form a testable hypothesis.
* Change one suspected cause at a time.
* Use breakpoints instead of adding excessive temporary print statements.
* Inspect variable values and data types.
* Check boundary conditions and invalid inputs.
* Investigate concurrency and timing issues separately.
* Verify network requests and database interactions.
* Use profiling tools when performance is the problem.
* Avoid suppressing exceptions without understanding their causes.
* Avoid making unrelated changes during bug fixes.
* Add regression tests for fixed defects.
* Remove temporary debugging code before release.
* Protect credentials and sensitive information in logs.
* Document recurring issues and their resolutions.
* Verify the fix in an environment similar to production.

# 🗁 Choosing the Right Debugging Tool

| Problem | Recommended Tool |
|---|---|
| JavaScript frontend errors | Chrome DevTools |
| React component state | React Developer Tools |
| Python application errors | pdb, debugpy, PyCharm |
| C and C++ application crashes | GDB, LLDB |
| Windows crash dumps | WinDbg |
| Network packet problems | Wireshark, tcpdump |
| HTTP request failures | Postman, curl, Insomnia |
| Linux system call problems | strace |
| Linux service failures | systemctl, journalctl |
| Memory leaks in native programs | Valgrind, AddressSanitizer |
| Python performance bottlenecks | cProfile, py-spy |
| Linux CPU bottlenecks | perf |
| Distributed application errors | OpenTelemetry, Jaeger |
| Container startup failures | docker logs, docker inspect |
| Kubernetes pod failures | kubectl, k9s, stern |
| Production application exceptions | Sentry |
| Mobile application crashes | Firebase Crashlytics |

# 🗁 Practical Checklist

* [ ] Understand breakpoints and step debugging.
* [ ] Learn variable and expression inspection.
* [ ] Practice debugging with an IDE.
* [ ] Use browser developer tools.
* [ ] Learn a command-line debugger.
* [ ] Understand stack traces and exception handling.
* [ ] Practice structured logging.
* [ ] Learn basic network troubleshooting.
* [ ] Inspect HTTP requests and responses.
* [ ] Use memory analysis tools.
* [ ] Learn CPU profiling.
* [ ] Inspect Linux processes and system calls.
* [ ] Debug Docker containers.
* [ ] Troubleshoot Kubernetes workloads.
* [ ] Understand core dump analysis.
* [ ] Practice debugging database interactions.
* [ ] Add regression tests after fixing defects.
* [ ] Document important debugging findings.

# 🗁 Useful Official Resources

| Resource | Website |
|---|---|
| Visual Studio Code Debugging | <https://code.visualstudio.com/docs/debugtest/debugging> |
| IntelliJ IDEA Debugging | <https://www.jetbrains.com/help/idea/debugging-code.html> |
| Visual Studio Debugger | <https://learn.microsoft.com/en-us/visualstudio/debugger/> |
| Chrome DevTools | <https://developer.chrome.com/docs/devtools/> |
| Firefox Developer Tools | <https://firefox-source-docs.mozilla.org/devtools-user/> |
| Safari Developer Tools | <https://developer.apple.com/documentation/safari-developer-tools> |
| React Developer Tools | <https://github.com/facebook/react/tree/main/packages/react-devtools> |
| Redux DevTools | <https://github.com/reduxjs/redux-devtools> |
| Vue DevTools | <https://devtools.vuejs.org/> |
| GDB | <https://sourceware.org/gdb/documentation/> |
| LLDB | <https://lldb.llvm.org/> |
| WinDbg | <https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/> |
| Python pdb | <https://docs.python.org/3/library/pdb.html> |
| debugpy | <https://github.com/microsoft/debugpy> |
| ipdb | <https://github.com/gotcha/ipdb> |
| Node.js Inspector | <https://nodejs.org/api/inspector.html> |
| Node.js Debugging | <https://nodejs.org/en/learn/getting-started/debugging> |
| journalctl | <https://www.freedesktop.org/software/systemd/man/latest/journalctl.html> |
| Python Logging | <https://docs.python.org/3/library/logging.html> |
| Loguru | <https://loguru.readthedocs.io/> |
| Wireshark | <https://www.wireshark.org/> |
| tcpdump | <https://www.tcpdump.org/> |
| curl | <https://curl.se/docs/> |
| MTR | <https://github.com/traviscross/mtr> |
| Valgrind | <https://valgrind.org/> |
| AddressSanitizer | <https://clang.llvm.org/docs/AddressSanitizer.html> |
| Heaptrack | <https://github.com/KDE/heaptrack> |
| Linux perf | <https://perf.wiki.kernel.org/> |
| cProfile | <https://docs.python.org/3/library/profile.html> |
| py-spy | <https://github.com/benfred/py-spy> |
| OpenTelemetry | <https://opentelemetry.io/> |
| Jaeger | <https://www.jaegertracing.io/> |
| Zipkin | <https://zipkin.io/> |
| Grafana Tempo | <https://grafana.com/oss/tempo/> |
| Docker CLI | <https://docs.docker.com/reference/cli/docker/> |
| Kubernetes kubectl | <https://kubernetes.io/docs/reference/kubectl/> |
| k9s | <https://github.com/derailed/k9s> |
| stern | <https://github.com/stern/stern> |
| strace | <https://strace.io/> |
| coredumpctl | <https://www.freedesktop.org/software/systemd/man/latest/coredumpctl.html> |
| Sentry | <https://sentry.io/> |
| Firebase Crashlytics | <https://firebase.google.com/products/crashlytics> |
| Git bisect | <https://git-scm.com/docs/git-bisect> |

# 🗁 Summary

Debugging tools help developers investigate software defects, runtime errors, performance bottlenecks, memory problems, network failures, and infrastructure issues.

A capable developer should understand IDE debugging, browser developer tools, command-line debuggers, structured logging, network analysis, and performance profiling.

The most effective debugging approach combines reproducible test cases, systematic evidence collection, root cause analysis, targeted fixes, and regression testing.
