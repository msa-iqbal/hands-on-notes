# macOS Activity Monitor

Activity Monitor is a built-in macOS graphical utility for monitoring applications, processes, and system resource utilization.

It provides real-time information about how processes use CPU, memory, energy, disk, and network resources.

Activity Monitor is useful for:

* Identifying applications consuming excessive CPU.
* Investigating high memory usage.
* Finding unresponsive applications.
* Monitoring energy consumption.
* Inspecting disk activity.
* Examining network usage.
* Viewing process details and hierarchy.
* Terminating problematic processes.

Activity Monitor provides a graphical alternative to command-line utilities such as `top`, `ps`, and `lsof`.

# 🗁 Opening Activity Monitor

There are several ways to launch Activity Monitor.

**Using Spotlight**

1. Press `Command + Space`.
2. Type `Activity Monitor`.
3. Press `Enter`.

**Using Finder**

1. Open Finder.
2. Navigate to Applications.
3. Open Utilities.
4. Double-click Activity Monitor.

Its application path is:

```text
/System/Applications/Utilities/Activity Monitor.app
```

Open it from Terminal:

```zsh
open -a "Activity Monitor"
```

# 🗁 Activity Monitor Interface

Activity Monitor provides a process list and several resource-monitoring tabs.

```mermaid
flowchart TD
    A["Activity Monitor"] --> B["System Monitoring"]

    B --> C["CPU Usage"]
    B --> D["Memory Usage"]
    B --> E["Energy Usage"]
    B --> F["Disk Activity"]
    B --> G["Network Activity"]

    C --> H["Process List"]
    D --> H
    E --> H
    F --> H
    G --> H

    H --> I["Process Name"]
    H --> J["Resource Consumption"]
    H --> K["Process Details"]

    I --> L["Identify Resource-Intensive Processes"]
    J --> L
    K --> L
```

The main interface includes:

* Process list.
* Process search field.
* Process information controls.
* Resource category tabs.
* CPU usage summary.
* Memory usage summary.
* System resource graphs.

The interface may differ slightly between macOS versions.

# 🗁 Process List

The process list displays applications and background processes currently known to the system.

Common columns include:

| Column | Description |
|---|---|
| Process Name | Name of the application or process |
| PID | Process identifier |
| User | Account running the process |
| % CPU | CPU utilization |
| CPU Time | Total accumulated CPU execution time |
| Threads | Number of threads |
| Idle Wake Ups | Number of times a process wakes the system from idle |
| Memory | Memory attributed to the process |
| Kind | Process architecture, such as Apple or Intel |

Available columns depend on the selected tab and macOS version.

# 🗁 Searching Processes

Activity Monitor includes a search field for locating processes.

Search by application or process name.

For example:

* Safari
* Finder
* Terminal
* WindowServer
* kernel_task

Searching is useful when many processes are running.

You can also filter and inspect processes using the View menu.

# 🗁 Process Hierarchy

Activity Monitor can display processes according to their parent-child relationships.

This helps identify helper processes and other subprocesses associated with applications.

Open the View menu and select the process hierarchy or related process view when available.

A simplified example:

```text
Safari
  |
  +-- Web Content
  |
  +-- Networking
  |
  +-- GPU Process
  |
  +-- Helper Process
```

Modern applications frequently use multiple processes to isolate responsibilities and improve stability.

# 🗁 CPU Tab

The CPU tab displays processor utilization for running processes.

```mermaid
flowchart TD
    A["macOS Activity Monitor"] --> B["CPU Tab"]

    B --> C["CPU Usage Graph"]
    B --> D["Process List"]

    C --> E["System CPU Usage"]
    C --> F["User CPU Usage"]
    C --> G["Idle CPU Capacity"]

    D --> H["Process Name"]
    D --> I["% CPU"]
    D --> J["CPU Time"]
    D --> K["Threads"]

    E --> L["Monitor CPU Performance"]
    F --> L
    G --> L
    H --> L
    I --> L
    J --> L
    K --> L
```

Important columns include:

| Column | Description |
|---|---|
| Process Name | Process identifier by name |
| % CPU | Percentage of CPU capacity being used |
| CPU Time | Accumulated CPU execution time |
| Threads | Number of threads |
| Idle Wake Ups | Frequency of waking the system from idle |

Sort by `% CPU` to identify processes consuming the most processor resources.

# 🗁 Understanding CPU Usage

Activity Monitor divides overall CPU activity into categories.

| Category | Meaning |
|---|---|
| System | CPU time spent executing system and kernel work |
| User | CPU time spent executing user-level processes |
| Idle | CPU capacity not currently being used |

A high CPU value does not always indicate a problem.

For example:

* Video encoding can legitimately use substantial CPU resources.
* Software compilation can consume many CPU cores.
* Browser tabs may execute JavaScript and rendering workloads.
* A process stuck in an execution loop may consume CPU unnecessarily.

Investigate sustained high utilization rather than treating every temporary increase as a fault.

# 🗁 CPU Load and Multiple Cores

Modern Macs have multiple CPU cores, and Apple Silicon processors may contain different types of CPU cores.

A process's CPU percentage can exceed 100% when it uses multiple cores.

For example, a process using approximately two fully occupied CPU cores may appear near 200% CPU utilization, depending on how the metric is reported.

The total CPU capacity depends on the processor and the monitoring tool's reporting conventions.

# 🗁 CPU History

Activity Monitor provides a CPU history graph.

The graph helps identify:

* Sustained CPU utilization.
* Sudden spikes.
* Background processing activity.
* Periods of CPU inactivity.

Open the Window menu and select CPU History when available.

The history graph is useful when investigating performance problems that occur intermittently.

# 🗁 Memory Tab

The Memory tab displays process memory usage and overall memory pressure.

```mermaid
flowchart TD
    A["macOS Activity Monitor"] --> B["Memory Tab"]

    B --> C["Memory Pressure Graph"]
    B --> D["Physical Memory"]
    B --> E["Memory Used"]
    B --> F["Cached Files"]
    B --> G["Swap Used"]

    B --> H["Process Memory Usage"]

    H --> I["Process Name"]
    H --> J["Memory Consumption"]
    H --> K["Compressed Memory"]

    C --> L["Monitor Memory Performance"]
    D --> L
    E --> L
    F --> L
    G --> L
    I --> L
    J --> L
    K --> L
```

Important columns include:

| Column | Description |
|---|---|
| Memory | Memory attributed to the process |
| Compressed Memory | Memory stored in compressed form |
| Threads | Number of process threads |
| Ports | Number of Mach ports associated with the process |
| PID | Process identifier |
| User | Account running the process |

Sort by Memory to identify processes with high memory usage.

# 🗁 Memory Pressure

Memory Pressure is a key indicator of system memory health.

It reflects how effectively macOS can satisfy memory demands.

```mermaid
flowchart TD
    A["Activity Monitor"] --> B["Memory Pressure Graph"]

    B --> C["Green"]
    B --> D["Yellow"]
    B --> E["Red"]

    C --> F["Memory Resources Available"]
    D --> G["Increasing Memory Pressure"]
    E --> H["High Memory Pressure"]

    F --> I["System Memory Performance"]
    G --> I
    H --> J["Potential Performance Degradation"]

    I --> K["Monitor Memory Usage"]
    J --> K
```

The graph commonly uses three colors:

| Color | Interpretation |
|---|---|
| Green | Memory resources are being managed effectively |
| Yellow | Memory resources are becoming constrained |
| Red | Memory pressure is high |

Memory pressure is more informative than simply looking at free memory.

macOS uses memory compression and other memory-management techniques to keep applications running efficiently.

# 🗁 Memory Usage Components

Activity Monitor's Memory tab provides a summary of memory allocation.

Important components include:

| Component | Description |
|---|---|
| App Memory | Memory used by applications |
| Wired Memory | Memory that cannot be compressed or paged out in the usual way |
| Compressed | Memory compressed by macOS to reduce physical memory usage |
| Cached Files | Memory used to cache files and improve performance |
| Swap Used | Storage space used to extend available virtual memory |

The displayed values help explain how macOS manages physical memory.

# 🗁 Memory Investigation

To investigate high memory usage:

1. Open Activity Monitor.
2. Select the Memory tab.
3. Sort processes by Memory.
4. Identify applications consuming unusually large amounts.
5. Inspect their process details.
6. Check overall Memory Pressure.
7. Determine whether the usage is expected for the workload.
8. Close or restart problematic applications when appropriate.

A large memory allocation alone does not prove that an application has a memory leak.

A memory leak is a condition in which an application retains memory it no longer needs and fails to release it.

# 🗁 Energy Tab

The Energy tab displays application energy consumption.

```mermaid
flowchart TD
    A["macOS Activity Monitor"] --> B["Energy Tab"]

    B --> C["Energy Impact"]
    B --> D["12 hr Power"]
    B --> E["App Nap"]
    B --> F["Preventing Sleep"]
    B --> G["Graphics Card"]

    B --> H["Process List"]

    H --> I["Application Name"]
    H --> J["Energy Consumption"]
    H --> K["Background Activity"]

    C --> L["Monitor Energy Usage"]
    D --> L
    E --> L
    F --> L
    G --> L
    I --> L
    J --> L
    K --> L

    L --> M["Identify High Energy Consumers"]
```

Important columns include:

| Column | Description |
|---|---|
| Energy Impact | Relative energy impact of a process |
| 12 hr Power | Longer-term energy usage indicator when available |
| App Nap | Indicates whether App Nap applies |
| Preventing Sleep | Indicates whether a process prevents system sleep |

Energy monitoring is particularly useful on MacBooks.

# 🗁 Energy Impact

Energy Impact represents an estimate of how much energy a process is consuming.

Higher values can indicate greater energy demand.

Common contributors include:

* Video playback.
* Browser activity.
* Background synchronization.
* Video conferencing.
* Rendering and encoding.
* Continuous network activity.
* CPU-intensive applications.

The value is a relative indicator, not a direct measurement of battery percentage consumed.

# 🗁 App Nap

App Nap is a macOS power-management feature that reduces the energy usage of eligible applications when they are inactive.

It helps conserve battery power when applications are not actively visible or performing important background work.

Activity Monitor can show whether App Nap applies to an application.

Applications performing certain background activities may not qualify for App Nap.

# 🗁 Disk Tab

The Disk tab displays process-level disk activity.

```mermaid
flowchart TD
    A["macOS Activity Monitor"] --> B["Disk Tab"]

    B --> C["Disk Reads"]
    B --> D["Disk Writes"]
    B --> E["Bytes Read"]
    B --> F["Bytes Written"]

    B --> G["Process List"]

    G --> H["Process Name"]
    G --> I["Bytes Read"]
    G --> J["Bytes Written"]

    C --> K["Monitor Disk Activity"]
    D --> K
    E --> K
    F --> K
    H --> K
    I --> K
    J --> K

    K --> L["Identify Disk-Intensive Processes"]
```

Important columns include:

| Column | Description |
|---|---|
| Bytes Read | Total bytes read by the process |
| Bytes Written | Total bytes written by the process |
| Reads In | Number of read operations |
| Writes Out | Number of write operations |
| PID | Process identifier |

These metrics help identify applications generating significant disk activity.

# 🗁 Disk Activity Graph

Activity Monitor displays disk activity through a graph.

It helps identify:

* High disk read activity.
* High disk write activity.
* Continuous background disk operations.
* Sudden storage activity spikes.

A process performing large amounts of disk I/O may be:

* Downloading files.
* Extracting archives.
* Compiling software.
* Synchronizing cloud storage.
* Updating applications.
* Processing media files.

High disk activity is not necessarily a problem. Investigate whether it corresponds to expected application behavior.

# 🗁 Network Tab

The Network tab displays process-level network activity.

```mermaid
flowchart TD
    A["macOS Activity Monitor"] --> B["Network Tab"]

    B --> C["Data Received"]
    B --> D["Data Sent"]
    B --> E["Packets Received"]
    B --> F["Packets Sent"]

    B --> G["Process List"]

    G --> H["Process Name"]
    G --> I["Bytes Received"]
    G --> J["Bytes Sent"]

    C --> K["Monitor Network Activity"]
    D --> K
    E --> K
    F --> K
    H --> K
    I --> K
    J --> K

    K --> L["Identify Network-Intensive Processes"]
```

Important columns include:

| Column | Description |
|---|---|
| Sent Bytes | Data sent by a process |
| Rcvd Bytes | Data received by a process |
| Sent Packets | Number of packets sent |
| Rcvd Packets | Number of packets received |
| PID | Process identifier |

These values help identify applications with substantial network activity.

# 🗁 Network Activity Investigation

Use the Network tab to investigate:

* Unexpected background data transfers.
* Large application downloads.
* Cloud synchronization.
* Browser network activity.
* Applications communicating continuously.

Activity Monitor provides process-level network statistics, but it does not replace a dedicated packet analyzer or network monitoring system.

For detailed connection information, use command-line tools such as:

```zsh
lsof -i -n -P
```

# 🗁 Inspecting Process Information

Activity Monitor allows you to inspect detailed information about a selected process.

Select a process and open its information window.

Depending on the macOS version, available information may include:

* Process name.
* PID.
* Parent process.
* User account.
* CPU usage.
* Memory usage.
* Open files and ports.
* Thread information.
* Process architecture.

This is useful for identifying the role and resource consumption of unfamiliar processes.

# 🗁 Sampling a Process

Activity Monitor provides a process-sampling feature.

Sampling captures information about a process's execution over a short period.

It can help investigate:

* CPU-intensive applications.
* Unresponsive processes.
* Repeated function calls.
* Unexpected execution behavior.

To sample a process:

1. Open Activity Monitor.
2. Select the target process.
3. Open the process information window.
4. Select Sample when available.
5. Review the generated sample report.

Sampling is a diagnostic technique rather than a permanent performance-monitoring solution.

# 🗁 Force Quitting Processes

Activity Monitor can terminate applications and processes.

To force quit an application:

1. Open Activity Monitor.
2. Find the application.
3. Select its process.
4. Click the Stop button.
5. Choose Quit or Force Quit.

```mermaid
flowchart TD
    A["Activity Monitor"] --> B["Select Process"]
    B --> C["Click Stop Button"]

    C --> D{"Choose Action"}

    D --> E["Quit"]
    D --> F["Force Quit"]

    E --> G["Request Normal Process Termination"]
    F --> H["Immediately Terminate Process"]

    G --> I{"Process Exits?"}
    I -->|Yes| J["Process Stopped"]
    I -->|No| K["Consider Force Quit"]

    H --> J
```

The options have different behavior:

| Option | Behavior |
|---|---|
| Quit | Requests normal process termination |
| Force Quit | Forces the process to terminate |

Normal termination allows applications to perform cleanup and save state when possible.

Force Quit should be reserved for unresponsive applications or situations requiring immediate termination.

# 🗁 Process Hierarchy and Helper Processes

Modern macOS applications may launch several supporting processes.

For example, a browser can use separate processes for:

* User interface.
* Web content.
* Network communication.
* GPU rendering.
* Extensions.
* Background tasks.

This architecture improves isolation and can reduce the impact of a failure in one component.

When investigating an application, examine related processes rather than assuming that one visible application corresponds to a single process.

# 🗁 Activity Monitor vs Terminal Tools

Activity Monitor provides graphical process monitoring, while command-line utilities support automation and detailed investigation.

| Task | Activity Monitor | Terminal |
|---|---|---|
| View running processes | Process list | `ps` |
| Monitor CPU usage | CPU tab | `top` |
| Inspect memory pressure | Memory tab | `memory_pressure` |
| Find process by name | Search field | `pgrep` |
| Terminate process | Stop button | `kill` |
| Inspect open files | Process information | `lsof` |
| Monitor network activity | Network tab | `netstat`, `lsof` |
| Automate monitoring | Limited | Shell scripts |

Both approaches complement each other.

# 🗁 Troubleshooting Common Problems

| Problem | Investigation |
|---|---|
| High CPU usage | Sort the CPU tab by `% CPU` |
| High memory pressure | Inspect Memory Pressure and process memory |
| Rapid battery drain | Inspect Energy Impact |
| Unexpected disk activity | Sort the Disk tab by bytes written or read |
| Unexpected network usage | Inspect the Network tab |
| Unresponsive application | Inspect the process and try normal termination |
| Unknown background process | Inspect its parent process and executable information |
| Repeated application crashes | Examine related processes and system logs |

Avoid terminating unfamiliar system processes without understanding their role.

# 🗁 Practical Investigation: High CPU Usage

Consider a Mac that becomes slow because an application consumes excessive CPU.

Use this workflow:

**Step 1: Open Activity Monitor**

Launch Activity Monitor from Spotlight or Terminal.

**Step 2: Select CPU**

Open the CPU tab.

**Step 3: Sort by CPU Usage**

Click the `% CPU` column to identify the most resource-intensive processes.

**Step 4: Identify the Process**

Check the process name, PID, and user.

**Step 5: Inspect the Process**

Open the information window to examine its details.

**Step 6: Determine Whether Usage Is Expected**

Check whether the application is performing a CPU-intensive operation such as compilation, rendering, or media processing.

**Step 7: Terminate if Necessary**

Attempt normal termination first. Use Force Quit only when required.

**Step 8: Verify Recovery**

Observe CPU utilization and system responsiveness after the process terminates.

# 🗁 Practical Exercises

1. Open Activity Monitor using Spotlight.
2. Identify the currently running applications.
3. Sort processes by CPU usage.
4. Inspect the CPU History graph.
5. Identify the applications consuming the most memory.
6. Observe Memory Pressure while opening multiple applications.
7. Compare application Energy Impact.
8. Identify processes generating disk activity.
9. Inspect network usage by process.
10. Find the PID of Safari or another running application.
11. Inspect a process's information window.
12. Generate a sample report for a running process.
13. Terminate a test application using the normal Quit option.
14. Compare Activity Monitor with `ps`, `top`, and `lsof`.

# 🗁 Summary

Activity Monitor is an essential macOS utility for graphical process and system-resource monitoring.

Its main monitoring areas include:

* CPU utilization.
* Memory usage and pressure.
* Energy impact.
* Disk activity.
* Network activity.
* Process hierarchy and details.

It also provides tools for sampling and terminating processes.

Understanding Activity Monitor makes it easier to identify performance bottlenecks, investigate application behavior, and maintain a responsive macOS environment.
