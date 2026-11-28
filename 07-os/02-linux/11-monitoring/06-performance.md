# Linux Performance Optimization

Linux performance optimization is the process of improving system responsiveness, resource utilization, application performance, and overall efficiency.

A well-optimized Linux system should provide:

* Fast application startup.
* Responsive desktop interactions.
* Efficient CPU and memory utilization.
* Low storage and network latency.
* Reliable multitasking.
* Efficient container and development workloads.
* Stable operation under sustained workloads.

Performance optimization should begin with measurement rather than blindly applying configuration changes. A system that is slow because of insufficient RAM requires a different solution from one experiencing CPU thermal throttling or storage bottlenecks.

This guide covers Linux performance monitoring, bottleneck identification, benchmarking, Ubuntu workstation optimization, kernel tuning, storage optimization, and practical troubleshooting.

# 🗁 Understanding Linux Performance

System performance depends on several hardware and software components.

| Component | Performance Impact |
|---|---|
| CPU | Application execution and computation |
| RAM | Multitasking and memory-intensive workloads |
| Storage | Boot time, application loading, and file operations |
| Network | Download speed, latency, and network-dependent applications |
| GPU | Graphics rendering, video processing, and GPU workloads |
| Kernel | Process scheduling, memory management, and device handling |
| Desktop Environment | Graphical responsiveness and background resource consumption |
| Applications | Application-specific CPU, memory, and I/O requirements |
| Cooling | Sustained CPU and GPU performance |

A bottleneck occurs when one component limits the performance of the entire workload.

For example:

* Insufficient RAM causes memory pressure and swapping.
* A slow HDD increases application startup and file access times.
* High CPU utilization can delay application execution.
* Thermal throttling reduces processor frequency.
* Slow DNS resolution delays the initial connection to websites.
* Excessive background processes consume resources unnecessarily.

# 🗁 Establishing a Performance Baseline

Before modifying system configuration, collect basic hardware and resource information.

**CPU information**

```bash
lscpu
```

**Memory information**

```bash
free -h
```

**Storage devices**

```bash
lsblk
```

**Filesystem usage**

```bash
df -h
```

**Kernel information**

```bash
uname -a
```

**Ubuntu release information**

```bash
lsb_release -a
```

**System uptime and load averages**

```bash
uptime
```

These commands establish the initial state of the system.

Record the results before applying optimizations so that performance changes can be evaluated objectively.

# 🗁 Understanding CPU Performance

The CPU executes application instructions and performs computational operations.

Important CPU performance characteristics include:

* Number of CPU cores.
* Number of logical processors.
* Clock frequency.
* CPU architecture.
* Cache size.
* Instruction set support.
* CPU governor.
* Thermal limits.
* Power limits.

Inspect CPU information:

```bash
lscpu
```

Display CPU frequency information where available:

```bash
lscpu | grep -i mhz
```

Inspect the current CPU governor:

```bash
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```

The available interfaces depend on the processor and active CPU frequency driver.

Modern processors dynamically adjust their frequency according to workload, temperature, power limits, and operating-system policy.

# 🗁 CPU Frequency Scaling

CPU frequency scaling allows the processor to adjust its operating frequency according to system demand.

Common governor names include:

| Governor | Behavior |
|---|---|
| performance | Requests the highest available frequency policy |
| powersave | Requests a lower-power frequency policy |
| schedutil | Uses scheduler utilization information |
| ondemand | Dynamically adjusts frequency based on load on supported systems |
| conservative | Gradually adjusts frequency according to load |

The available governors depend on the CPU frequency driver.

Inspect the active frequency driver:

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_driver
```

Inspect the available governors:

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_governors
```

Some systems use modern drivers such as `intel_pstate` or `amd-pstate`, which do not necessarily expose every traditional governor.

**Using Ubuntu power profiles**

On systems with `power-profiles-daemon`, inspect available power profiles:

```bash
powerprofilesctl list
```

Display the active profile:

```bash
powerprofilesctl get
```

Set performance mode when supported:

```bash
powerprofilesctl set performance
```

Return to balanced mode:

```bash
powerprofilesctl set balanced
```

Performance mode may increase power consumption, fan noise, and temperature. It is most useful for workloads that benefit from higher sustained CPU performance.

On laptops, balanced mode is often a better default.

Avoid configuring multiple competing power-management tools simultaneously. For example, TLP and power-profiles-daemon can conflict when both attempt to control power settings.

# 🗁 Understanding Memory Performance

RAM stores active processes, application data, filesystem cache, and other information required by the operating system.

Insufficient memory can cause:

* Application slowdowns.
* Increased swapping.
* Browser tab reloads.
* Container performance problems.
* Database performance degradation.
* Out-of-memory process termination.

Check memory usage:

```bash
free -h
```

Monitor memory continuously:

```bash
watch -n 2 free -h
```

Inspect detailed memory information:

```bash
cat /proc/meminfo
```

Inspect processes by memory consumption:

```bash
ps aux --sort=-%mem | head -20
```

Linux uses available memory for filesystem cache and buffers. Therefore, low free memory does not automatically indicate a memory shortage.

Pay attention to the `available` value in `free -h`.

# 🗁 ZRAM Optimization

ZRAM creates a compressed block device in RAM.

Instead of writing some memory pages directly to slower storage, the system can compress them and retain them in memory.

Benefits include:

* Reduced pressure on physical RAM.
* Less reliance on disk-backed swapping.
* Improved responsiveness under memory pressure.
* Reduced storage I/O caused by swapping.

Install ZRAM tools on Ubuntu:

```bash
sudo apt update
sudo apt install zram-tools
```

On Ubuntu releases using the `zram-tools` service, enable and start it:

```bash
sudo systemctl enable --now zramswap.service
```

Check whether the service exists:

```bash
systemctl status zramswap.service
```

Inspect active swap devices:

```bash
swapon --show
```

Inspect ZRAM devices:

```bash
zramctl
```

The exact service and configuration mechanism depends on the installed ZRAM implementation. Some distributions use different packages or systemd configuration.

ZRAM is particularly useful on systems with limited physical RAM or workloads that experience memory pressure.

However, ZRAM consumes CPU time for compression and decompression. Its configuration should reflect available RAM, CPU capacity, and workload requirements.

# 🗁 Optimizing Memory Swapping

Linux uses virtual memory and swap space to manage memory pressure.

The `vm.swappiness` parameter influences the kernel's preference for swapping anonymous memory pages relative to retaining filesystem cache.

Inspect the current value:

```bash
cat /proc/sys/vm/swappiness
```

Inspect cache pressure:

```bash
cat /proc/sys/vm/vfs_cache_pressure
```

Create a dedicated configuration file:

```bash
sudo nano /etc/sysctl.d/99-performance.conf
```

Example configuration:

```ini
vm.swappiness=10
vm.vfs_cache_pressure=50
```

Apply the configuration:

```bash
sudo sysctl --system
```

Verify:

```bash
sysctl vm.swappiness
sysctl vm.vfs_cache_pressure
```

**Understanding the parameters**

| Parameter | Purpose |
|---|---|
| `vm.swappiness` | Influences swapping behavior |
| `vm.vfs_cache_pressure` | Controls the kernel's tendency to reclaim VFS caches |

A lower swappiness value can be useful for certain desktop workloads, but it is not universally optimal.

Systems using ZRAM may benefit from a different swappiness value because compressed RAM swapping is not equivalent to disk swapping.

Measure actual memory pressure and workload performance before changing these parameters.

# 🗁 Storage Performance Optimization

Storage performance directly affects:

* Operating-system boot time.
* Application startup.
* Database operations.
* File extraction.
* Package installation.
* Development builds.
* Container image operations.

Common storage types include:

| Storage | Characteristics |
|---|---|
| HDD | Mechanical storage with relatively high access latency |
| SATA SSD | Flash storage with much lower latency than HDDs |
| NVMe SSD | High-throughput, low-latency storage using PCIe |

For most desktop and development systems, moving from an HDD to an SSD produces a more noticeable improvement than many software-level tweaks.

Inspect storage devices:

```bash
lsblk -o NAME,MODEL,SIZE,ROTA,TYPE,MOUNTPOINTS
```

The `ROTA` column indicates whether a device is reported as rotational.

Inspect filesystem usage:

```bash
df -h
```

Inspect disk activity:

```bash
iostat -xz 2
```

Install the required utility if unavailable:

```bash
sudo apt install sysstat
```

# 🗁 SSD TRIM Optimization

SSD TRIM allows the operating system to inform the storage device which blocks are no longer in use.

This helps the SSD manage internal garbage collection and maintain performance.

Ubuntu commonly configures periodic TRIM through `fstrim.timer`.

Enable the timer:

```bash
sudo systemctl enable --now fstrim.timer
```

Check its status:

```bash
systemctl status fstrim.timer
```

Inspect the next scheduled execution:

```bash
systemctl list-timers fstrim.timer
```

Run TRIM manually when appropriate:

```bash
sudo fstrim -av
```

Periodic TRIM is generally preferable to running it continuously.

Whether TRIM is supported depends on the storage device, filesystem, and storage stack.

# 🗁 Filesystem Selection

The filesystem affects storage management, reliability, features, and performance.

Common Linux filesystems include:

| Filesystem | Characteristics |
|---|---|
| ext4 | Mature general-purpose filesystem |
| Btrfs | Supports snapshots, checksums, and advanced storage features |
| XFS | Designed for scalable filesystems and large workloads |
| ZFS | Advanced storage management, checksums, and snapshots |

For a general Ubuntu desktop or development workstation, ext4 is a practical default.

Btrfs can be useful when snapshots and advanced filesystem features are important.

ZFS offers powerful storage capabilities but has additional operational and resource considerations.

There is no universally fastest filesystem for every workload. Performance depends on hardware, configuration, workload, and filesystem features.

# 🗁 Keeping Sufficient Free Disk Space

Maintaining sufficient free storage helps prevent problems caused by full filesystems, large temporary files, package operations, and application caches.

A practical desktop maintenance target is to keep approximately 15–20% of the filesystem free when possible.

This is a useful guideline rather than a strict requirement.

Check available storage:

```bash
df -h
```

Find large directories:

```bash
sudo du -xhd1 / 2>/dev/null | sort -h
```

Inspect a user's home directory:

```bash
du -h --max-depth=1 "$HOME" 2>/dev/null | sort -h
```

Identify large files:

```bash
find "$HOME" -type f -size +1G -print
```

Do not delete files simply because they occupy substantial space. Identify their purpose before removing them.

# 🗁 Monitoring Storage I/O

High storage utilization can make a system appear slow even when CPU utilization is low.

Install I/O monitoring tools:

```bash
sudo apt install sysstat iotop
```

Monitor disk statistics:

```bash
iostat -xz 2
```

Monitor processes performing disk I/O:

```bash
sudo iotop
```

Important metrics include:

* Read throughput.
* Write throughput.
* I/O operations per second.
* I/O wait time.
* Average request latency.
* Device utilization.

High device utilization combined with high latency can indicate a storage bottleneck.

# 🗁 Network Performance

Network performance affects web applications, remote development, package downloads, cloud services, containers, and database connections.

Important metrics include:

* Bandwidth.
* Latency.
* Packet loss.
* Jitter.
* DNS resolution time.
* Network interface errors.

Inspect network interfaces:

```bash
ip addr
```

Inspect routing information:

```bash
ip route
```

Monitor network traffic:

```bash
ip -s link
```

Install additional monitoring tools:

```bash
sudo apt install nload iftop
```

Run:

```bash
nload
```

Or:

```bash
sudo iftop
```

# 🗁 DNS Performance Optimization

DNS translates domain names into IP addresses.

Slow DNS resolution can delay the initial connection to websites and other network services.

However, changing DNS providers does not increase the bandwidth of an existing connection or make every network operation faster.

Inspect DNS configuration:

```bash
resolvectl status
```

Ubuntu systems using `systemd-resolved` can be configured through:

```bash
sudo nano /etc/systemd/resolved.conf
```

Example configuration:

```ini
[Resolve]
DNS=1.1.1.1 1.0.0.1
FallbackDNS=8.8.8.8 8.8.4.4
```

Apply the configuration:

```bash
sudo systemctl restart systemd-resolved
```

Verify:

```bash
resolvectl status
```

The example uses Cloudflare and Google public DNS resolvers.

Choose a DNS provider based on latency, availability, privacy requirements, and network policy.

# 🗁 CPU and Memory Monitoring Tools

Several tools help identify resource-intensive processes.

Install common monitoring utilities:

```bash
sudo apt install htop btop sysstat
```

Install additional tools where supported:

```bash
sudo apt install iotop nvtop
```

Some packages may require additional repositories or may not be available for every Ubuntu release.

**htop**

```bash
htop
```

Provides an interactive process monitor with CPU, memory, load, and process information.

**btop**

```bash
btop
```

Provides a graphical terminal dashboard for CPU, memory, disks, network, and processes.

**iotop**

```bash
sudo iotop
```

Shows processes performing disk I/O.

**nvtop**

```bash
nvtop
```

Provides GPU monitoring for supported devices.

# 🗁 System Load and CPU Bottlenecks

Linux load average represents the average number of tasks that are running or waiting for CPU time, along with tasks in uninterruptible sleep.

Check load averages:

```bash
uptime
```

Example:

```text
load average: 1.20, 1.45, 1.30
```

The three values represent approximately:

* Last 1 minute.
* Last 5 minutes.
* Last 15 minutes.

Load average must be interpreted relative to the number of available CPU cores.

For example, a load average of 4 on a system with 4 logical CPUs is different from the same load on a system with 16 logical CPUs.

Inspect CPU usage:

```bash
top
```

Inspect CPU statistics:

```bash
mpstat -P ALL 2
```

Look for:

* High user CPU utilization.
* High system CPU utilization.
* High I/O wait.
* Excessive context switching.
* Processes continuously consuming CPU.

# 🗁 Reducing Boot Time

Boot time depends on firmware initialization, bootloader configuration, storage performance, kernel initialization, and system services.

Measure total boot time:

```bash
systemd-analyze
```

Inspect service startup duration:

```bash
systemd-analyze blame
```

Inspect the critical startup chain:

```bash
systemd-analyze critical-chain
```

List enabled services:

```bash
systemctl list-unit-files --state=enabled --type=service
```

Inspect a service:

```bash
systemctl status bluetooth.service
```

A service appearing near the top of `systemd-analyze blame` does not automatically mean it is delaying the entire boot process. Parallel service startup and dependencies affect the actual boot critical path.

**Disabling unnecessary services**

For example, if Bluetooth is not required:

```bash
sudo systemctl disable --now bluetooth.service
```

If printer support is not required:

```bash
sudo systemctl disable --now cups.service
```

Only disable services when you understand their purpose and have confirmed that your hardware and applications do not need them.

Do not disable networking, storage, security, display, or system services merely to reduce the service count.

# 🗁 Desktop Environment Performance

The desktop environment influences graphical responsiveness and resource consumption.

Popular Linux desktop environments include:

| Desktop Environment | General Characteristics |
|---|---|
| GNOME | Modern integrated desktop |
| KDE Plasma | Feature-rich and highly customizable |
| XFCE | Lightweight traditional desktop |
| LXQt | Lightweight Qt-based desktop |
| MATE | Classic desktop experience |
| Cinnamon | Traditional desktop with modern features |

For resource-constrained hardware, XFCE and LXQt are worth considering.

GNOME and KDE Plasma can work very well on modern hardware, but actual resource consumption depends on configuration, extensions, applications, and background services.

For an Ubuntu GNOME desktop, disabling animations can improve perceived responsiveness.

Disable GNOME animations:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

Enable animations again:

```bash
gsettings set org.gnome.desktop.interface enable-animations true
```

This changes desktop animation behavior. It does not increase CPU processing power or storage throughput.

# 🗁 Startup Applications

Unnecessary startup applications can consume CPU, memory, and disk resources after login.

Inspect GNOME autostart entries:

```bash
ls -la ~/.config/autostart/
```

Inspect system-wide autostart entries:

```bash
ls -la /etc/xdg/autostart/
```

The GNOME Startup Applications utility was available in older environments, but `gnome-session-properties` may not be installed or supported by every modern Ubuntu release.

Use the desktop's supported startup application settings or inspect individual application configuration.

Disable applications that are not required at login, but preserve security tools, synchronization services, and other applications you depend on.

# 🗁 Package and Software Cleanup

Unused packages and cached files can consume storage and increase maintenance overhead.

Update package metadata:

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt full-upgrade
```

Remove unused dependencies:

```bash
sudo apt autoremove
```

Clean downloaded package archives:

```bash
sudo apt clean
```

Inspect installed package sizes:

```bash
dpkg-query -Wf '${Installed-Size}\t${Package}\n' | sort -n
```

Display the largest installed packages first:

```bash
dpkg-query -Wf '${Installed-Size}\t${Package}\n' | sort -nr | head -20
```

Removing unnecessary applications can reclaim storage, but package cleanup does not automatically make the CPU or desktop faster.

# 🗁 Snap Package Maintenance

Snap packages are distributed through the Snap packaging system.

Inspect installed snaps:

```bash
snap list
```

Inspect Snap storage usage:

```bash
sudo du -sh /var/lib/snapd/snaps
```

Remove an application that is no longer needed:

```bash
sudo snap remove package-name
```

Replace `package-name` with the actual installed snap name.

Snap applications can have different startup and resource characteristics from native packages. Their performance depends on the application, hardware, packaging, and system configuration.

Do not remove system-critical snaps without understanding their dependencies.

# 🗁 Reducing System Journal Storage

Systemd journal logs can consume storage over time.

Check current journal disk usage:

```bash
journalctl --disk-usage
```

Edit the journald configuration:

```bash
sudo nano /etc/systemd/journald.conf
```

Set a maximum storage target:

```ini
SystemMaxUse=200M
```

Restart the service:

```bash
sudo systemctl restart systemd-journald
```

Verify the new disk usage:

```bash
journalctl --disk-usage
```

The configured value is a storage limit, not a requirement to immediately reduce the journal to that size.

Retain sufficient logs for troubleshooting and system auditing.

# 🗁 Browser Performance Optimization

Modern browsers can consume significant amounts of RAM and CPU, particularly when many tabs and extensions are active.

For Chrome and Chromium-based browsers:

* Enable Memory Saver where available.
* Remove unnecessary extensions.
* Close unused tabs.
* Avoid unnecessary background applications.
* Review browser task-manager statistics.
* Use efficient website and application workflows.

For Google Chrome, open:

```text
chrome://settings/performance
```

Inspect browser processes through:

```text
Shift + Esc
```

Browser performance is especially important for software developers who frequently use documentation, dashboards, web applications, and multiple development tools.

# 🗁 Development Workstation Optimization

Software development workloads can involve large repositories, IDEs, language servers, build systems, package managers, databases, containers, and file watchers.

These workloads can create significant memory, CPU, storage, and filesystem monitoring demands.

A development workstation benefits from sufficient RAM, fast storage, and carefully configured background services.

# 🗁 Increasing Inotify Limits

Linux inotify allows applications to monitor filesystem events.

Development tools commonly use filesystem watchers for:

* VS Code.
* Node.js.
* React.
* Angular.
* Webpack.
* Vite.
* Docker-related workflows.
* Large source-code repositories.

Large repositories can exceed the default number of available file watches.

Create a dedicated configuration file:

```bash
sudo nano /etc/sysctl.d/99-inotify.conf
```

Add:

```ini
fs.inotify.max_user_watches=524288
fs.inotify.max_user_instances=1024
```

Apply the configuration:

```bash
sudo sysctl --system
```

Verify:

```bash
sysctl fs.inotify.max_user_watches
sysctl fs.inotify.max_user_instances
```

These values are examples, not universal requirements. Increase them when development tools report that they have reached filesystem watcher limits.

# 🗁 Docker Performance Optimization

Docker workloads can consume substantial storage and system resources.

Common sources of unnecessary storage usage include:

* Unused images.
* Stopped containers.
* Build cache.
* Unused networks.
* Unused volumes.

Inspect Docker disk usage:

```bash
docker system df
```

Inspect running containers:

```bash
docker ps
```

Inspect all containers:

```bash
docker ps -a
```

Remove unused Docker resources:

```bash
docker system prune
```

Remove unused images as well:

```bash
docker system prune -a
```

The `-a` option removes all unused images, not just dangling images. Images that are not currently referenced by containers may need to be downloaded or rebuilt later.

For unused volumes:

```bash
docker volume ls
```

Inspect a volume:

```bash
docker volume inspect volume-name
```

Remove unused volumes only after confirming that their data is no longer needed:

```bash
docker volume prune
```

Avoid running destructive cleanup commands without checking what will be removed.

For development systems, use `.dockerignore` files, multi-stage builds, and appropriate image layers to reduce build context and image size.

# 🗁 Thermal Performance Optimization

CPU and GPU temperatures directly affect sustained performance.

When hardware reaches its thermal limits, the processor may reduce its operating frequency to protect itself.

This behavior is called thermal throttling.

Install sensor utilities:

```bash
sudo apt install lm-sensors
```

Detect supported sensors:

```bash
sudo sensors-detect
```

Display temperatures:

```bash
sensors
```

Monitor continuously:

```bash
watch -n 2 sensors
```

Potential causes of excessive temperatures include:

* Dust accumulation.
* Poor airflow.
* Blocked cooling vents.
* Faulty cooling fans.
* High ambient temperature.
* Inadequate thermal contact.
* Sustained heavy workloads.

A temperature of 85–90°C may be concerning for some systems, but the actual thermal limits depend on the CPU and GPU models.

Compare measured temperatures against the manufacturer's specifications.

# 🗁 Improving Cooling and Airflow

Good cooling allows the CPU and GPU to maintain higher performance under sustained workloads.

Practical improvements include:

* Cleaning dust from cooling fans and heatsinks.
* Keeping ventilation openings unobstructed.
* Improving case airflow.
* Checking fan operation.
* Using an appropriate cooling solution.
* Monitoring temperatures under load.

For laptops, avoid operating the system on surfaces that block ventilation.

Do not assume that changing CPU frequency settings can compensate for inadequate cooling.

# 🗁 Benchmarking System Performance

Benchmarking measures system performance using repeatable workloads.

A benchmark provides measurable results that can be compared before and after configuration changes.

Common benchmarking categories include:

| Category | Measurement |
|---|---|
| CPU | Computation speed |
| Memory | Memory throughput and latency |
| Storage | Sequential and random I/O |
| Network | Bandwidth and latency |
| Application | Startup and execution time |

Always use the same benchmark configuration when comparing results.

# 🗁 CPU Benchmarking with Sysbench

Install Sysbench:

```bash
sudo apt install sysbench
```

Run a CPU benchmark:

```bash
sysbench cpu run
```

Run a benchmark with a specified number of threads:

```bash
sysbench cpu --threads=4 run
```

Run a memory benchmark:

```bash
sysbench memory run
```

The results depend on CPU model, operating frequency, thread count, memory configuration, and background activity.

# 🗁 Disk Benchmarking with Fio

`fio` is a flexible storage benchmarking utility.

Install:

```bash
sudo apt install fio
```

Create a sequential read test file in a temporary directory:

```bash
mkdir -p /tmp/fio-test
```

Run a sequential read benchmark:

```bash
fio --name=read-test \
    --filename=/tmp/fio-test/testfile \
    --size=1G \
    --rw=read \
    --bs=1M \
    --iodepth=16 \
    --direct=1 \
    --runtime=30 \
    --time_based \
    --group_reporting
```

Run a sequential write benchmark:

```bash
fio --name=write-test \
    --filename=/tmp/fio-test/testfile \
    --size=1G \
    --rw=write \
    --bs=1M \
    --iodepth=16 \
    --direct=1 \
    --runtime=30 \
    --time_based \
    --group_reporting
```

The write test overwrites the test file. Use a dedicated test file with sufficient available storage.

Do not run destructive benchmarks directly against a mounted system disk or a raw block device containing important data.

Remove the test directory after benchmarking:

```bash
rm -rf /tmp/fio-test
```

Important fio metrics include:

* Read and write bandwidth.
* IOPS.
* Average latency.
* Latency distribution.
* Queue depth.

# 🗁 Network Benchmarking with Iperf3

Iperf3 measures network throughput between two systems.

Install:

```bash
sudo apt install iperf3
```

On the server:

```bash
iperf3 -s
```

On the client:

```bash
iperf3 -c SERVER_IP
```

Replace `SERVER_IP` with the address of the server.

Test reverse-direction throughput:

```bash
iperf3 -c SERVER_IP -R
```

This helps distinguish network performance problems from application-level delays.

# 🗁 Advanced Performance Profiling

Linux provides advanced tools for identifying CPU, kernel, and application bottlenecks.

**perf**

Install performance tools:

```bash
sudo apt install linux-tools-common linux-tools-generic
```

Depending on the running kernel, a matching `linux-tools` package may also be required.

Inspect CPU performance counters:

```bash
perf stat ls
```

Profile a command:

```bash
perf record -g -- ./application
```

Inspect the profile:

```bash
perf report
```

Some profiling operations require additional permissions or kernel configuration.

**pidstat**

Inspect process resource consumption:

```bash
pidstat 2
```

Inspect CPU usage:

```bash
pidstat -u 2
```

Inspect memory usage:

```bash
pidstat -r 2
```

**vmstat**

Inspect system resource statistics:

```bash
vmstat 2
```

These tools help identify whether a performance problem originates from CPU execution, memory pressure, scheduling, or storage activity.

# 🗁 Advanced Kernel Performance Settings

Linux exposes many kernel parameters through `sysctl`.

Inspect all available kernel parameters:

```bash
sysctl -a
```

Inspect a specific parameter:

```bash
sysctl vm.swappiness
```

Persistent configuration files are commonly stored in:

```text
/etc/sysctl.conf
/etc/sysctl.d/
```

For example, inotify limits and memory-management settings can be configured through dedicated files in `/etc/sysctl.d/`.

Avoid applying random kernel tuning values from optimization guides. Kernel parameters can affect memory management, networking, scheduling, and system stability.

Make one change at a time and benchmark the result.

# 🗁 Preload and Application Startup

Preload is a service designed to observe application usage patterns and load frequently used application data into memory.

On systems where the package is available:

```bash
sudo apt install preload
```

Inspect the service:

```bash
systemctl status preload
```

Preload is an older optimization approach and is not generally necessary on modern Ubuntu desktops with sufficient RAM and fast SSD storage.

It can increase background activity and memory usage. Benchmark application startup before deciding whether it provides a benefit.

# 🗁 Power Management and Laptop Optimization

Laptops require a balance between performance, battery life, temperature, and fan noise.

Common power-management considerations include:

* CPU frequency policy.
* Screen brightness.
* Display refresh rate.
* Wireless power management.
* Sleep and suspend behavior.
* Background services.
* Battery charging policy.

Inspect power profiles:

```bash
powerprofilesctl list
```

Display the active profile:

```bash
powerprofilesctl get
```

On supported systems, select a balanced profile:

```bash
powerprofilesctl set balanced
```

TLP is another laptop power-management tool:

```bash
sudo apt install tlp
```

However, TLP and `power-profiles-daemon` can conflict when both manage the same hardware settings.

Choose a compatible power-management approach for the Ubuntu release and hardware instead of enabling competing tools.

# 🗁 Building an Ubuntu Performance Optimization Plan

The following configuration is a practical starting point for a modern Ubuntu development workstation.

| Area | Suggested Configuration |
|---|---|
| Operating System | Supported Ubuntu LTS release |
| Storage | NVMe SSD |
| RAM | 16–32 GB or more depending on workload |
| Filesystem | ext4 for general-purpose use |
| Memory | ZRAM where beneficial |
| Swapping | Tuned according to memory and workload |
| SSD Maintenance | Periodic TRIM |
| CPU | Balanced or performance policy as appropriate |
| Desktop | GNOME on modern hardware; XFCE or LXQt for constrained systems |
| Development | Appropriate inotify limits |
| Containers | Regular Docker storage inspection |
| Cooling | Adequate airflow and temperature monitoring |
| Storage Space | Maintain sufficient free capacity |
| Monitoring | htop, btop, iotop, sysstat |

This is a starting profile rather than a universal configuration. Actual requirements depend on the CPU, RAM, storage, workload, and whether the machine is a desktop or laptop.

# 🗁 Ultimate Ubuntu Performance Optimization Workflow

For a high-performance Ubuntu workstation used for software development, containers, databases, browsers, IDEs, and multitasking, follow this sequence.

**Step 1: Start with the right hardware**

Recommended priorities:

1. NVMe SSD for storage-intensive workloads.
2. 16–32 GB RAM or more for heavy multitasking.
3. A modern CPU with sufficient cores and threads.
4. Effective cooling.

Check hardware:

```bash
lscpu
free -h
lsblk
```

If Ubuntu is installed on an HDD, upgrading to an SSD will usually produce a much larger improvement than minor software tweaks.

**Step 2: Keep Ubuntu updated**

```bash
sudo apt update
sudo apt full-upgrade
sudo apt autoremove
```

Review package changes before confirming upgrades.

**Step 3: Configure ZRAM where useful**

```bash
sudo apt install zram-tools
```

For installations using the corresponding systemd service:

```bash
sudo systemctl enable --now zramswap.service
```

Verify:

```bash
swapon --show
zramctl
```

**Step 4: Configure memory management**

Create:

```bash
sudo nano /etc/sysctl.d/99-performance.conf
```

Example:

```ini
vm.swappiness=10
vm.vfs_cache_pressure=50
```

Apply:

```bash
sudo sysctl --system
```

Adjust these values according to actual memory pressure and the selected swap configuration.

**Step 5: Enable periodic SSD TRIM**

```bash
sudo systemctl enable --now fstrim.timer
```

Verify:

```bash
systemctl status fstrim.timer
```

**Step 6: Install monitoring utilities**

```bash
sudo apt install htop btop iotop sysstat
```

Useful commands:

```bash
htop
btop
sudo iotop
iostat -xz 2
```

**Step 7: Analyze boot time**

```bash
systemd-analyze
systemd-analyze blame
systemd-analyze critical-chain
```

Inspect unnecessary services before disabling anything.

**Step 8: Review CPU power policy**

```bash
powerprofilesctl list
powerprofilesctl get
```

Use performance mode for workloads that benefit from it:

```bash
powerprofilesctl set performance
```

Return to balanced mode when appropriate:

```bash
powerprofilesctl set balanced
```

**Step 9: Reduce unnecessary desktop animations**

For GNOME:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

Restore animations:

```bash
gsettings set org.gnome.desktop.interface enable-animations true
```

**Step 10: Review startup applications**

Inspect:

```bash
ls -la ~/.config/autostart/
```

Disable unnecessary applications through the desktop's supported startup settings.

**Step 11: Review Snap applications**

```bash
snap list
```

Remove only applications that are no longer needed:

```bash
sudo snap remove package-name
```

**Step 12: Configure journal storage**

Inspect:

```bash
journalctl --disk-usage
```

Edit:

```bash
sudo nano /etc/systemd/journald.conf
```

Example:

```ini
SystemMaxUse=200M
```

Restart:

```bash
sudo systemctl restart systemd-journald
```

**Step 13: Optimize browser usage**

* Enable Memory Saver where available.
* Remove unnecessary extensions.
* Close unused tabs.
* Monitor browser processes.
* Avoid unnecessary background applications.

**Step 14: Maintain free storage**

```bash
df -h
```

Keep sufficient space for system updates, development builds, containers, databases, and temporary files.

**Step 15: Review DNS configuration**

Inspect:

```bash
resolvectl status
```

Select a suitable DNS provider when DNS resolution is a measured bottleneck or when a different resolver is required by network policy.

**Step 16: Configure development filesystem watchers**

Create:

```bash
sudo nano /etc/sysctl.d/99-inotify.conf
```

Add:

```ini
fs.inotify.max_user_watches=524288
fs.inotify.max_user_instances=1024
```

Apply:

```bash
sudo sysctl --system
```

**Step 17: Maintain Docker storage**

Inspect:

```bash
docker system df
```

Remove unused resources when appropriate:

```bash
docker system prune
```

Use `docker system prune -a` only when you also intend to remove all unused images.

**Step 18: Select an appropriate filesystem**

For a general Ubuntu workstation, ext4 is a practical default.

Consider Btrfs when snapshot capabilities are important.

**Step 19: Remove unnecessary packages**

```bash
sudo apt autoremove --purge
```

Inspect large packages:

```bash
dpkg-query -Wf '${Installed-Size}\t${Package}\n' | sort -nr | head -20
```

**Step 20: Select an appropriate desktop environment**

For a modern workstation, GNOME and KDE Plasma are capable desktop environments.

For systems with limited resources, XFCE and LXQt are worth considering.

**Step 21: Benchmark the system**

CPU:

```bash
sysbench cpu run
```

Storage:

```bash
fio --name=read-test \
    --filename=/tmp/performance-test \
    --size=1G \
    --rw=read \
    --bs=1M \
    --direct=1 \
    --group_reporting
```

Use a dedicated test file and remove it after testing.

**Step 22: Evaluate advanced kernel optimizations**

Use `perf`, `pidstat`, `vmstat`, and application profiling to identify actual bottlenecks.

Avoid unnecessary kernel modifications.

**Step 23: Check thermal performance**

```bash
sensors
```

Investigate abnormal temperatures, fan problems, and thermal throttling.

# 🗁 Example Performance Monitoring Workflow

Consider a development workstation that becomes slow when running VS Code, Docker, a browser, and a local database simultaneously.

A systematic investigation can identify the actual bottleneck.

**Check CPU utilization**

```bash
htop
```

Identify processes consuming excessive CPU.

**Check available memory**

```bash
free -h
```

Look for low available memory and increased swap activity.

**Check storage activity**

```bash
iostat -xz 2
```

Identify devices experiencing high utilization and latency.

**Check disk capacity**

```bash
df -h
```

Look for filesystems approaching capacity.

**Check container resource usage**

```bash
docker stats
```

Identify containers consuming excessive CPU or memory.

**Check thermal conditions**

```bash
sensors
```

Determine whether the processor is experiencing thermal constraints.

**Apply a targeted optimization**

Examples:

* Add RAM if memory pressure is persistent.
* Move development workloads to an SSD if storage is the bottleneck.
* Reduce unnecessary browser extensions and tabs.
* Limit container resource consumption.
* Improve cooling if thermal throttling occurs.
* Tune file watchers if development tools reach inotify limits.

**Benchmark again**

Repeat the same workload and compare CPU utilization, memory pressure, storage latency, and application response time.

# 🗁 Common Performance Problems and Solutions

| Problem | Possible Cause | Investigation |
|---|---|---|
| Slow boot | Slow storage or delayed services | `systemd-analyze` |
| Slow applications | Storage latency or insufficient memory | `iostat`, `free -h` |
| High CPU usage | CPU-intensive processes | `htop`, `pidstat` |
| High memory usage | Too many applications or memory leaks | `free -h`, `ps` |
| Heavy swapping | Memory pressure | `swapon --show`, `vmstat` |
| Slow development builds | CPU, memory, or storage bottleneck | `htop`, `iostat` |
| Slow Docker workloads | Resource limits or storage pressure | `docker stats`, `docker system df` |
| High temperatures | Poor cooling or sustained load | `sensors` |
| Slow website startup | DNS or network latency | `resolvectl`, network tests |
| Slow graphical desktop | GPU, extensions, or compositor issues | Desktop and system monitoring |

# 🗁 Performance Optimization Best Practices

* Measure performance before making changes.
* Identify the actual bottleneck.
* Upgrade storage before applying minor software tweaks when using an HDD.
* Install sufficient RAM for the intended workload.
* Use ZRAM where it provides measurable benefits.
* Configure swap behavior according to the workload.
* Enable periodic SSD TRIM where supported.
* Maintain adequate free storage.
* Monitor CPU, memory, and storage activity.
* Keep the operating system and applications updated.
* Disable only unnecessary services.
* Avoid competing power-management tools.
* Maintain proper CPU and GPU cooling.
* Use repeatable benchmarks.
* Change one major configuration at a time.
* Keep backups before modifying important system configuration.
* Prefer measurable improvements over optimization folklore.

# 🗁 Practical Exercises

**Exercise 1: Collect Hardware Information**

Run:

```bash
lscpu
free -h
lsblk
df -h
```

Document your CPU, memory capacity, storage devices, and available disk space.

**Exercise 2: Monitor CPU Usage**

Run:

```bash
htop
```

Identify the three processes using the most CPU resources.

**Exercise 3: Inspect Memory Pressure**

Run:

```bash
free -h
swapon --show
vmstat 2
```

Determine whether your system is using swap and whether memory pressure is occurring.

**Exercise 4: Inspect Storage Performance**

Run:

```bash
iostat -xz 2
```

Observe read/write throughput, device utilization, and latency.

**Exercise 5: Configure ZRAM**

Install an appropriate ZRAM implementation for your Ubuntu release.

Verify:

```bash
zramctl
swapon --show
```

Record the compressed device size and swap usage.

**Exercise 6: Enable SSD TRIM**

Run:

```bash
systemctl status fstrim.timer
```

Verify whether periodic TRIM is enabled.

**Exercise 7: Analyze Boot Performance**

Run:

```bash
systemd-analyze
systemd-analyze blame
systemd-analyze critical-chain
```

Identify services that contribute to the boot critical path.

**Exercise 8: Inspect CPU Power Management**

Run:

```bash
powerprofilesctl get
```

Inspect available CPU frequency interfaces:

```bash
ls /sys/devices/system/cpu/cpu0/cpufreq/
```

Determine which power-management interfaces are available on your hardware.

**Exercise 9: Optimize GNOME Animations**

Disable animations:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

Observe the desktop response and restore the original setting when finished:

```bash
gsettings set org.gnome.desktop.interface enable-animations true
```

**Exercise 10: Configure Inotify**

Create a configuration file under `/etc/sysctl.d/`.

Apply the settings and verify them with:

```bash
sysctl fs.inotify.max_user_watches
```

**Exercise 11: Inspect Docker Resource Usage**

Run:

```bash
docker system df
docker stats
```

Identify containers and images consuming the most resources.

**Exercise 12: Benchmark CPU Performance**

Run:

```bash
sysbench cpu run
```

Record the result and compare it after changing one performance-related setting.

**Exercise 13: Monitor System Temperature**

Run:

```bash
sensors
```

Observe temperature changes during normal and sustained workloads.

**Exercise 14: Build a Performance Report**

Collect CPU, memory, storage, network, and temperature information.

Create a report containing:

* Initial system configuration.
* Identified bottlenecks.
* Changes applied.
* Benchmark results before optimization.
* Benchmark results after optimization.
* Remaining performance limitations.

# 🗁 Knowledge Check

1. What is a performance bottleneck?
2. Which hardware upgrade generally provides a major improvement when Ubuntu runs on an HDD?
3. What is the purpose of ZRAM?
4. How does `vm.swappiness` influence memory management?
5. What is the purpose of SSD TRIM?
6. Which command displays available memory?
7. What does Linux load average represent?
8. What is CPU frequency scaling?
9. What is the difference between balanced and performance power profiles?
10. How can you inspect boot time?
11. What is the purpose of `systemd-analyze critical-chain`?
12. Why should unnecessary services not be disabled blindly?
13. How can GNOME animations be disabled?
14. What is the purpose of inotify?
15. Why might Docker consume substantial storage?
16. What is the difference between `docker system prune` and `docker system prune -a`?
17. How can disk I/O bottlenecks be identified?
18. What is thermal throttling?
19. What is the purpose of Sysbench?
20. How can Fio be used to benchmark storage?
21. Why should storage benchmarks use dedicated test files?
22. What does Iperf3 measure?
23. Why is a performance baseline important?
24. Why should kernel tuning values be changed cautiously?
25. How can you determine whether a slow development workstation is limited by CPU, memory, or storage?

# 🗁 Key Takeaways

* Linux performance depends on CPU, RAM, storage, networking, cooling, kernel behavior, and applications.
* Performance optimization should begin with measurement and bottleneck identification.
* NVMe SSDs and sufficient RAM can significantly improve development workstation performance.
* ZRAM can reduce disk-backed swapping by compressing memory pages.
* Swappiness and other kernel parameters should be tuned according to actual workloads.
* Periodic TRIM helps supported SSDs manage unused storage blocks.
* CPU frequency scaling balances performance and power consumption.
* GNOME animations can be disabled to improve perceived desktop responsiveness.
* Boot analysis helps identify startup delays.
* Inotify limits can be increased for development tools that monitor large repositories.
* Docker storage cleanup can reclaim space, but destructive cleanup commands require care.
* CPU and GPU temperatures influence sustained performance.
* Sysbench, Fio, and Iperf3 provide repeatable CPU, storage, and network benchmarks.
* Advanced profiling tools help identify bottlenecks before applying optimizations.
* The best configuration is the one that delivers measurable improvements without sacrificing reliability.

# 🗁 Further Reading

* Ubuntu Documentation: <https://documentation.ubuntu.com/>
* Ubuntu Server Documentation: <https://documentation.ubuntu.com/server/>
* Linux Kernel Documentation: <https://docs.kernel.org/>
* Linux Performance: <https://www.brendangregg.com/linuxperf.html>
* systemd Documentation: <https://www.freedesktop.org/software/systemd/man/>
* Sysbench: <https://github.com/akopytov/sysbench>
* Fio: <https://github.com/axboe/fio>
* Iperf3: <https://iperf.fr/>
* Docker Documentation: <https://docs.docker.com/>
* GNOME Documentation: <https://help.gnome.org/>
* TLP Documentation: <https://linrunner.de/tlp/>
* ZRAM Documentation: <https://docs.kernel.org/admin-guide/blockdev/zram.html>
