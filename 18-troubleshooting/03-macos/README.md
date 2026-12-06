# macOS Troubleshooting

macOS troubleshooting involves identifying, diagnosing, and resolving problems affecting Apple Mac computers, including MacBook Air, MacBook Pro, iMac, Mac mini, Mac Studio, and Mac Pro.

macOS problems can originate from hardware failures, operating system corruption, incompatible applications, incorrect configurations, storage limitations, network problems, or software updates.

This section provides practical troubleshooting procedures for diagnosing common macOS problems.

# 🗁 Troubleshooting Topics

The macOS troubleshooting section covers the following topics in the specified order:

| File | Topic | Description |
|---|---|---|
| `01-boot-failure.md` | Boot Failure | Diagnose Macs that cannot start, remain stuck during startup, or display startup errors |
| `02-software-installation-failure.md` | Software Installation Failure | Troubleshoot application installation, package, permissions, and compatibility problems |
| `03-permission-denied.md` | Permission Denied | Diagnose file, folder, application, and system permission problems |
| `04-disk-not-detected.md` | Disk Not Detected | Investigate internal and external storage devices that macOS cannot recognize |
| `05-disk-space-full.md` | Disk Space Full | Identify storage consumption and safely recover disk space |
| `06-network-not-working.md` | Network Not Working | Troubleshoot Wi-Fi, Ethernet, connectivity, and network configuration problems |
| `07-dns-not-working.md` | DNS Not Working | Diagnose DNS resolution failures and incorrect DNS configuration |
| `08-service-not-starting.md` | Service Not Starting | Investigate macOS background services and launch failures |
| `09-application-crash.md` | Application Crash | Diagnose applications that unexpectedly terminate or become unresponsive |
| `10-high-cpu-usage.md` | High CPU Usage | Identify processes consuming excessive processor resources |
| `11-high-memory-usage.md` | High Memory Usage | Investigate memory pressure, application memory consumption, and resource exhaustion |

# 🗁 General macOS Troubleshooting Tools

macOS provides several built-in utilities for diagnosing system problems.

| Tool | Purpose | How to Open |
|---|---|---|
| Activity Monitor | Monitor CPU, memory, energy, disk, and network usage | Applications → Utilities → Activity Monitor |
| Disk Utility | Inspect, erase, partition, and repair supported storage volumes | Applications → Utilities → Disk Utility |
| Console | Inspect system logs, crash reports, and diagnostic messages | Applications → Utilities → Console |
| System Information | Inspect hardware, software, devices, and system configuration | Apple Menu → About This Mac → More Info → System Report |
| Terminal | Execute diagnostic commands and administrative operations | Applications → Utilities → Terminal |
| Network Utility alternatives | Diagnose network connectivity and configuration | Terminal |
| Apple Diagnostics | Test supported Mac hardware components | Startup diagnostic procedure for the Mac model |

# 🗁 Essential macOS Diagnostic Commands

### 🖆 Check macOS Version

```bash
sw_vers
```

### 🖆 Display Hardware Information

```bash
system_profiler SPHardwareDataType
```

### 🖆 Check Storage Usage

```bash
df -h
```

### 🖆 Display Mounted Filesystems

```bash
mount
```

### 🖆 Display Running Processes

```bash
ps aux
```

### 🖆 Monitor System Activity

```bash
top
```

### 🖆 Display Network Interfaces

```bash
ifconfig
```

### 🖆 Display Network Configuration

```bash
networksetup -listallnetworkservices
```

### 🖆 Check DNS Configuration

```bash
scutil --dns
```

### 🖆 Display System Logs

```bash
log show --last 1h --style compact
```

These commands provide diagnostic information. Some operations require administrator privileges, and output can vary depending on the macOS version and hardware.

# 🗁 General Troubleshooting Methodology

Follow a systematic process when diagnosing macOS problems.

**Step 1: Identify the Problem**

Record the affected Mac model, macOS version, error message, and observed symptoms.

**Step 2: Determine the Scope**

Identify whether the problem affects:

* One application.
* One user account.
* Multiple user accounts.
* External devices.
* Network connectivity.
* The entire operating system.

**Step 3: Collect Diagnostic Information**

Use Activity Monitor, Console, System Information, Disk Utility, and Terminal as appropriate.

**Step 4: Identify Recent Changes**

Investigate recent:

* macOS updates.
* Application installations.
* Configuration changes.
* Driver or peripheral changes.
* Hardware upgrades.
* Security or permission changes.

**Step 5: Apply a Targeted Correction**

Use the least disruptive solution that addresses the identified cause.

**Step 6: Verify the Result**

Repeat the operation that originally failed and confirm normal system behavior.

**Step 7: Document the Incident**

Record the root cause, corrective action, and verification result.

# 🗁 Important macOS Recovery and Maintenance Tools

| Tool | Purpose |
|---|---|
| Safe Mode | Helps isolate problems caused by startup software and other components |
| macOS Recovery | Provides recovery and maintenance utilities |
| Disk Utility First Aid | Checks and repairs supported filesystem and volume problems |
| Apple Diagnostics | Tests supported hardware components |
| Time Machine | Restores files and supported system data from backups |
| Software Update | Installs available macOS updates |
| Console | Investigates system logs and diagnostic reports |

Recovery procedures and startup key combinations differ between Apple silicon and Intel-based Macs. Always identify the Mac architecture before following hardware-specific instructions.

# 🗁 Important Data Protection Practices

Before performing significant troubleshooting:

* Back up important files.
* Verify that Time Machine backups are available when used.
* Confirm whether important data exists only on the affected Mac.
* Avoid erasing disks before verifying backups.
* Record existing network and system configurations.
* Preserve diagnostic logs when investigating recurring failures.
* Avoid modifying protected system files unnecessarily.

# 🗁 Troubleshooting Best Practices

* Identify the exact macOS version and Mac architecture.
* Use built-in diagnostic utilities before installing third-party tools.
* Prefer Apple-supported troubleshooting procedures.
* Review system logs before making major configuration changes.
* Keep macOS and applications updated.
* Maintain regular backups.
* Avoid executing commands copied from untrusted sources.
* Use administrator privileges only when required.
* Protect user data during repairs and recovery operations.
* Verify system stability after every significant correction.

# 🗁 Troubleshooting Workflow

```mermaid
flowchart TD
    A["macOS Problem Reported"] --> B["Identify Mac Model and macOS Version"]
    B --> C["Collect Symptoms and Error Messages"]
    C --> D["Determine Problem Scope"]
    D --> E["Inspect Logs and System Resources"]
    E --> F["Identify Probable Root Cause"]
    F --> G["Apply Targeted Troubleshooting"]
    G --> H["Verify System Operation"]
    H --> I{"Problem Resolved?"}
    I -->|Yes| J["Document Resolution"]
    I -->|No| K["Perform Advanced Diagnostics"]
    K --> F
```

# 🗁 Conclusion

Effective macOS troubleshooting requires a structured diagnostic approach, appropriate use of built-in tools, and careful protection of user data.

The following documents cover common macOS failures individually, beginning with boot failure and continuing through application and system resource problems.
