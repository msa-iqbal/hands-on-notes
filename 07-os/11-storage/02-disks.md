# Disks

A disk is a storage device used to store digital information. Operating systems use disks to retain files, applications, databases, operating-system components, and other data.

Disks may use magnetic, semiconductor, or other storage technologies. Their performance, capacity, reliability, and physical characteristics depend on the underlying technology and interface.

Understanding disks is essential for storage administration, system installation, partition management, performance optimization, and troubleshooting.

# 🗁 Disk Fundamentals

### 🖆 What Is a Disk?

A disk is a storage device that provides persistent storage for digital information.

Common disk technologies include:

* Hard Disk Drives (HDDs).
* Solid-State Drives (SSDs).
* NVMe SSDs.
* External storage drives.
* Enterprise storage devices.

Operating systems detect storage devices and expose them through device-management interfaces.

### 🖆 Physical Disk and Logical Disk

A physical disk represents an actual storage device.

Examples:

* A 1 TB SATA HDD.
* A 512 GB NVMe SSD.
* An external USB SSD.

A logical disk represents storage presented by an operating system or storage-management layer.

Logical disks may be created from:

* Physical disks.
* RAID arrays.
* Logical volume managers.
* Virtual disk files.
* Storage pools.
* Network storage systems.

### 🖆 Disk Capacity

Disk capacity represents the amount of data a storage device can hold.

Common advertised capacities include:

* 128 GB.
* 256 GB.
* 512 GB.
* 1 TB.
* 2 TB.
* 4 TB.

The operating system may display a different numerical capacity because manufacturers generally use decimal units while some operating-system interfaces use binary units.

For example:

$$
1\ \text{TB} = 1{,}000{,}000{,}000{,}000\ \text{bytes}
$$

$$
1\ \text{TiB} = 1{,}099{,}511{,}627{,}776\ \text{bytes}
$$

Additional space may be consumed by partition tables, filesystem metadata, and reserved areas.

### 🖆 Disk Geometry

Traditional HDDs organize physical data using:

* Platters.
* Tracks.
* Sectors.
* Cylinders.
* Read/write heads.

Modern storage devices often expose logical block addresses rather than requiring operating systems to manage physical geometry directly.

# 🗁 Hard Disk Drive (HDD)

### 🖆 What Is an HDD?

A Hard Disk Drive is a magnetic storage device that records data on rotating platters.

An HDD contains mechanical components that move during read and write operations.

```mermaid
flowchart TD
    A["Hard Disk Drive (HDD)"] --> B["Mechanical Components"]

    B --> C["Platters"]
    B --> D["Spindle Motor"]
    B --> E["Actuator Arm"]
    B --> F["Read/Write Heads"]
    B --> G["Actuator"]

    D --> H["Rotate Platters"]
    C --> I["Store Magnetic Data"]
    E --> J["Position Read/Write Heads"]
    G --> J
    F --> K["Read Data"]
    F --> L["Write Data"]

    H --> M["Magnetic Data Storage and Retrieval"]
    I --> M
    J --> M
    K --> M
    L --> M
```

### 🖆 HDD Components

| Component | Purpose |
|---|---|
| Platters | Store magnetic data |
| Spindle | Rotates the platters |
| Read/write heads | Read and write magnetic information |
| Actuator arm | Positions the heads |
| Actuator | Moves the actuator arm |
| Controller board | Controls drive operations |
| Cache | Temporarily buffers data |
| Enclosure | Protects internal components |

### 🖆 How an HDD Works

An HDD performs operations through mechanical movement and magnetic recording.

A simplified read operation:

1. The operating system requests data.
2. The storage controller receives the request.
3. The actuator positions the read head.
4. The platter rotates to the required location.
5. The head reads the magnetic information.
6. The controller transfers the data to the system.

A write operation follows a similar process but modifies the magnetic recording.

### 🖆 HDD Performance Characteristics

HDD performance depends on several factors:

* Rotational speed.
* Seek time.
* Rotational latency.
* Recording density.
* Cache size.
* Interface bandwidth.
* Workload characteristics.

Common rotational speeds include:

| Speed | Typical use |
|---|---|
| 5,400 RPM | General-purpose and low-power storage |
| 7,200 RPM | Desktop and general server storage |
| 10,000 RPM | Some enterprise workloads |
| 15,000 RPM | Specialized enterprise storage |

Higher rotational speed can reduce rotational latency, although actual performance also depends on other device characteristics.

### 🖆 HDD Advantages

* High storage capacity.
* Relatively low cost per gigabyte.
* Suitable for large data collections.
* Useful for backups and archival workloads.
* Widely supported.

### 🖆 HDD Limitations

* Mechanical components can wear out.
* Higher access latency than SSDs.
* More sensitive to physical shock.
* Mechanical noise.
* Higher power consumption in many configurations.

# 🗁 Solid-State Drive (SSD)

### 🖆 What Is an SSD?

A Solid-State Drive stores data using non-volatile semiconductor memory, typically NAND flash.

Unlike HDDs, SSDs do not contain rotating platters or mechanical read/write heads.

```mermaid
flowchart TD
    A["Solid State Drive (SSD)"] --> B["Electronic Components"]

    B --> C["NAND Flash Memory"]
    B --> D["SSD Controller"]
    B --> E["DRAM Cache"]
    B --> F["Firmware"]
    B --> G["Interface Connector"]

    D --> H["Read and Write Operations"]
    D --> I["Wear Leveling"]
    D --> J["Garbage Collection"]
    D --> K["Error Correction (ECC)"]

    C --> L["Non-Volatile Data Storage"]
    E --> M["Temporary Data Buffer"]
    F --> N["Drive Management"]
    G --> O["SATA or NVMe Communication"]

    H --> P["SSD Data Storage and Retrieval"]
    I --> P
    J --> P
    K --> P
    L --> P
    M --> P
```

### 🖆 SSD Components

| Component | Purpose |
|---|---|
| NAND flash memory | Stores persistent data |
| Controller | Manages storage operations |
| DRAM or other mapping storage | Supports address translation and buffering |
| Firmware | Controls device behavior |
| Cache | Improves selected operations |
| Interface | Connects the SSD to the system |

Not every SSD includes dedicated DRAM. Some devices use host memory or other techniques for mapping and caching.

### 🖆 How an SSD Works

An SSD stores information in NAND flash memory cells.

A simplified write operation:

1. The operating system sends a write request.
2. The SSD controller receives the request.
3. The Flash Translation Layer maps logical addresses to physical flash locations.
4. The controller manages available flash pages and blocks.
5. Data is programmed into NAND memory.
6. Mapping information is updated.

The Flash Translation Layer (FTL) hides physical flash organization from the operating system.

### 🖆 NAND Flash Types

Common NAND flash types include:

| Type | Bits per cell | General characteristic |
|---|---:|---|
| SLC | 1 | High endurance and performance |
| MLC | 2 | Higher density than SLC |
| TLC | 3 | Common balance of capacity and cost |
| QLC | 4 | Higher density and lower cost per bit |

Actual endurance and performance depend on the controller, NAND design, workload, and device firmware.

### 🖆 SSD Wear and Endurance

NAND flash has a finite number of program/erase cycles.

SSD controllers use techniques such as:

* Wear leveling.
* Garbage collection.
* Error correction.
* Bad block management.
* Over-provisioning.
* TRIM support.

These mechanisms help maintain performance and extend device lifespan.

### 🖆 SSD Advantages

* Low access latency.
* High random I/O performance.
* No moving mechanical parts.
* Low operating noise.
* Good shock resistance.
* Efficient power consumption in many systems.

### 🖆 SSD Limitations

* Finite write endurance.
* Higher cost per gigabyte in some markets.
* Performance varies by NAND type and controller.
* Sustained write performance may decrease after cache exhaustion.
* Recovery from some physical failures can be difficult.

# 🗁 NVMe Storage

### 🖆 What Is NVMe?

Non-Volatile Memory Express (NVMe) is a storage protocol designed for non-volatile memory devices.

NVMe commonly operates over PCI Express and provides an efficient interface between the operating system and high-performance storage devices.

```mermaid
flowchart TD
    A["M.2 NVMe SSD"] --> B["M.2 Form Factor"]
    A --> C["NVMe Protocol"]
    A --> D["PCI Express Interface"]

    B --> E["Compact Storage Module"]
    C --> F["High-Speed Storage Communication"]
    D --> G["PCIe Lanes"]

    G --> H["Motherboard M.2 Slot"]
    H --> I["PCIe Connection"]

    I --> J["SSD Controller"]
    J --> K["NAND Flash Memory"]
    J --> L["DRAM or HMB Cache"]

    K --> M["High-Speed Data Storage and Retrieval"]
    L --> M
```

### 🖆 NVMe Architecture

NVMe uses multiple submission and completion queues.

* Submission queues contain commands sent to the controller.
* Completion queues contain results returned by the controller.
* Queue architecture supports concurrent I/O operations.
* Interrupts and polling mechanisms help process completed operations.

This architecture reduces protocol overhead and supports high parallelism.

### 🖆 NVMe vs SATA

| Feature | SATA SSD | NVMe SSD |
|---|---|---|
| Common interface | SATA | PCIe |
| Protocol | AHCI | NVMe |
| Queue model | Limited queue structure | Multiple queues |
| Latency | Low | Generally lower |
| Throughput | Limited by SATA interface | Depends on PCIe generation and lanes |
| Common form factors | 2.5-inch, M.2 | M.2, U.2, PCIe add-in cards |

An M.2 device is not necessarily NVMe. M.2 is a form factor and connector specification; M.2 devices may use SATA or PCIe.

### 🖆 PCIe Generations

PCIe generations provide different bandwidth capabilities.

Common generations include:

* PCIe 3.0.
* PCIe 4.0.
* PCIe 5.0.
* PCIe 6.0.

Actual storage throughput depends on PCIe generation, lane count, controller capability, NAND performance, and thermal conditions.

### 🖆 NVMe Use Cases

NVMe is useful for:

* Operating-system drives.
* Database servers.
* Virtual machines.
* Development environments.
* High-performance applications.
* Large-scale data processing.

# 🗁 Disk Form Factors

### 🖆 3.5-Inch HDD

Commonly used in:

* Desktop computers.
* Workstations.
* NAS systems.
* Server storage arrays.

### 🖆 2.5-Inch Drives

Commonly used in:

* Laptops.
* Compact desktops.
* External drive enclosures.
* Enterprise storage systems.

Both HDDs and SATA SSDs may use this form factor.

### 🖆 M.2 Drives

M.2 is a compact internal storage form factor.

Common M.2 SSD lengths include:

* 1.
* 1.
* 1.
* 1.
*     1.

The number represents width and length in millimeters.

### 🖆 U.2 Drives

U.2 is a storage form factor and connector interface commonly associated with enterprise NVMe SSDs.

It supports storage devices designed for server and data-center environments.

### 🖆 PCIe Add-In Cards

Some high-performance SSDs are installed directly into PCIe expansion slots.

These devices are commonly used in workstations and servers.

# 🗁 Disk Interfaces and Connectivity

### 🖆 SATA Interface

SATA is commonly used by consumer HDDs and SATA SSDs.

Example device identification on Linux:

```bash
lsblk -o NAME,MODEL,SIZE,TRAN
```

### 🖆 SAS Interface

SAS is commonly used in enterprise storage systems.

It supports enterprise-oriented storage connectivity and is often integrated with RAID controllers and storage backplanes.

### 🖆 PCI Express Interface

PCIe connects high-performance storage devices to the system.

NVMe SSDs commonly use PCIe lanes to communicate with the processor or chipset.

### 🖆 USB Storage

USB provides external connectivity for storage devices.

Examples include:

* USB flash drives.
* External HDDs.
* External SSDs.
* Portable storage enclosures.

Inspect USB devices on Linux:

```bash
lsusb
```

### 🖆 Thunderbolt Storage

Thunderbolt provides high-bandwidth connectivity for external storage devices.

It is commonly used with external SSD enclosures and professional storage systems.

# 🗁 Disk Controllers

### 🖆 What Is a Disk Controller?

A disk controller manages communication between the operating system and storage hardware.

It handles commands, data transfer, device management, and selected error-handling operations.

### 🖆 Controller Types

Common controller technologies include:

* SATA controllers.
* SAS controllers.
* NVMe controllers.
* RAID controllers.
* Host Bus Adapters (HBAs).

### 🖆 Host Bus Adapter

An HBA connects a system to storage devices or storage networks.

It commonly provides connectivity for SAS and Fibre Channel storage environments.

### 🖆 RAID Controller

A RAID controller manages multiple physical disks as a logical storage arrangement.

Depending on the implementation, it may provide:

* RAID configuration.
* Data striping.
* Mirroring.
* Parity calculations.
* Cache management.
* Disk failure handling.

# 🗁 Disk Identification

### 🖆 Linux Disk Identification

List block devices:

```bash
lsblk
```

Display device models:

```bash
lsblk -d -o NAME,MODEL,SIZE,ROTA,TRAN
```

Display device identifiers:

```bash
sudo blkid
```

Inspect kernel device messages:

```bash
dmesg | grep -iE 'disk|nvme|ata|scsi'
```

Inspect PCI storage controllers:

```bash
lspci | grep -iE 'sata|nvme|storage|raid'
```

### 🖆 Windows Disk Identification

List physical disks:

```powershell
Get-Disk
```

Display detailed disk information:

```powershell
Get-Disk | Format-List *
```

List physical storage devices:

```powershell
Get-PhysicalDisk
```

Inspect disk hardware details:

```powershell
Get-CimInstance Win32_DiskDrive |
    Select-Object Model, InterfaceType, Size, Status
```

### 🖆 macOS Disk Identification

List disks:

```bash
diskutil list
```

Display disk information:

```bash
diskutil info disk0
```

Inspect hardware storage information:

```bash
system_profiler SPNVMeDataType SPSerialATADataType
```

The available hardware report sections depend on the Mac model and connected storage devices.

# 🗁 Disk Health and Reliability

### 🖆 SMART Technology

Self-Monitoring, Analysis and Reporting Technology (SMART) allows supported storage devices to expose health-related information.

SMART information may include:

* Temperature.
* Power-on hours.
* Reallocated sectors.
* Pending sectors.
* Uncorrectable errors.
* Wear indicators.
* Device error logs.

SMART data is useful for identifying potential storage problems, but it cannot guarantee that a drive will not fail.

### 🖆 Inspect SMART on Linux

Install smartmontools using the distribution's package manager.

For Debian-based systems:

```bash
sudo apt install smartmontools
```

Inspect device information:

```bash
sudo smartctl -i /dev/sda
```

Display SMART attributes:

```bash
sudo smartctl -a /dev/sda
```

Run a short self-test:

```bash
sudo smartctl -t short /dev/sda
```

Read the self-test results:

```bash
sudo smartctl -l selftest /dev/sda
```

NVMe devices may require device-specific SMART commands supported by the installed smartmontools version.

### 🖆 Inspect Disk Health on Windows

Display physical disk information:

```powershell
Get-PhysicalDisk |
    Select-Object FriendlyName, MediaType, HealthStatus, OperationalStatus
```

Inspect available reliability counters:

```powershell
Get-PhysicalDisk | Get-StorageReliabilityCounter
```

The available counters depend on the storage device and driver.

### 🖆 Inspect Disk Health on macOS

Inspect supported device information:

```bash
diskutil info disk0
```

The output may include a SMART status field when the device and connection expose SMART information.

# 🗁 Disk Performance

### 🖆 Sequential Performance

Sequential performance measures the speed of reading or writing large continuous data regions.

Typical workloads include:

* Video editing.
* Large file transfers.
* Backup operations.
* Media streaming.

### 🖆 Random I/O Performance

Random I/O performance measures the handling of storage operations across different locations.

Typical workloads include:

* Database queries.
* Operating-system activity.
* Virtual machines.
* Application workloads.

### 🖆 IOPS

Input/Output Operations Per Second measures how many storage operations a device can complete in a given period.

IOPS is important for workloads involving many small read and write operations.

### 🖆 Latency

Latency measures the time required to complete an I/O operation.

Low latency is particularly valuable for interactive applications and transactional database workloads.

### 🖆 Queue Depth

Queue depth represents the number of pending storage operations.

Storage devices may process multiple operations concurrently, depending on their architecture and workload.

Higher queue depth does not automatically mean better application performance.

### 🖆 Benchmarking Tools

Common disk benchmarking tools include:

| Tool | Platform | Purpose |
|---|---|---|
| `fio` | Linux, Windows, macOS | Flexible I/O benchmarking |
| `iostat` | Linux | I/O performance monitoring |
| CrystalDiskMark | Windows | Storage benchmarking |
| Blackmagic Disk Speed Test | macOS | Sequential performance testing |
| DiskSpd | Windows | Storage workload testing |

Benchmarking should use representative workloads and account for caching, device temperature, available space, and background activity.

# 🗁 Disk Maintenance

### 🖆 Firmware Updates

Storage manufacturers periodically release firmware updates to address compatibility, reliability, and performance issues.

Use the manufacturer's supported update procedure and verify the device model before applying an update.

### 🖆 TRIM Support

TRIM allows an operating system to inform an SSD that certain logical blocks no longer contain needed data.

This helps the SSD manage garbage collection and available flash blocks.

Check TRIM support on Linux:

```bash
lsblk --discard
```

Run a periodic discard operation where appropriate:

```bash
sudo fstrim -av
```

Continuous discard and periodic discard are alternative strategies; choose according to the filesystem, device, and system configuration.

### 🖆 Temperature Monitoring

High operating temperatures can affect storage performance and reliability.

Monitor available temperature information using supported hardware tools.

### 🖆 Avoid Unnecessary Defragmentation

Traditional HDDs may benefit from defragmentation because mechanical head movement affects access time.

SSDs do not require traditional defragmentation for performance in the same way. Operating systems use SSD-aware maintenance operations instead.

### 🖆 Maintain Free Space

Keeping adequate free space helps many filesystems and SSDs operate efficiently.

Low free space can cause:

* Application failures.
* Update failures.
* Reduced write performance.
* Filesystem allocation problems.
* Database growth issues.

# 🗁 Common Disk Problems

### 🖆 Disk Not Detected

Possible causes:

* Loose power or data connections.
* Incorrect firmware configuration.
* Missing storage drivers.
* Controller problems.
* Device failure.
* Unsupported interface or device configuration.

Troubleshooting should begin with physical connections and firmware detection, followed by operating-system device discovery.

### 🖆 Slow Disk Performance

Possible causes:

* High I/O workload.
* HDD fragmentation.
* Thermal throttling.
* Storage device wear.
* Low free space.
* Controller or driver problems.
* Background processes.
* Excessive queue depth.

Use platform-specific monitoring tools to identify the actual bottleneck.

### 🖆 Disk Errors

Possible causes:

* Bad sectors.
* Filesystem corruption.
* Connection instability.
* Controller errors.
* Power interruption.
* Device firmware defects.

Review operating-system logs and device health information.

### 🖆 SSD Wear

Possible indicators include:

* Increasing wear percentages.
* Reduced remaining life estimates.
* Media errors.
* Available spare capacity changes.
* Increasing uncorrectable errors.

Follow manufacturer guidance and maintain verified backups.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify Installed Disks

On Linux:

```bash
lsblk -d -o NAME,MODEL,SIZE,ROTA,TRAN
```

On Windows:

```powershell
Get-Disk
Get-PhysicalDisk
```

On macOS:

```bash
diskutil list
```

Record:

* Device name.
* Manufacturer and model.
* Capacity.
* Interface.
* Storage technology.
* Device type.

### 🖆 Exercise: Inspect SMART Information

On a supported Linux device:

```bash
sudo smartctl -a /dev/sda
```

Identify temperature, power-on hours, error information, and available health indicators.

### 🖆 Exercise: Compare HDD and SSD

Compare an HDD and SSD using the same workload.

Measure:

* Sequential read throughput.
* Sequential write throughput.
* Random read IOPS.
* Random write IOPS.
* Latency.
* Temperature.
* Power consumption, if available.

### 🖆 Exercise: Inspect Disk Activity

On Linux:

```bash
iostat -xz 1
```

On Windows, open Resource Monitor:

```powershell
resmon.exe
```

On macOS:

```bash
iostat -d 1
```

Observe how disk activity changes while applications read and write files.

### 🖆 Exercise: Build a Storage Inventory

Create a storage inventory containing:

| Field | Description |
|---|---|
| Device name | Operating-system device identifier |
| Model | Manufacturer and device model |
| Capacity | Total advertised capacity |
| Interface | SATA, SAS, PCIe, USB, or other |
| Technology | HDD, SATA SSD, NVMe SSD, or other |
| Health | Available device health status |
| Temperature | Reported operating temperature |
| Role | System, application, data, or backup storage |

# 🗁 Key Takeaways

* Disks provide persistent storage for operating systems, applications, and user data.
* HDDs use magnetic platters and mechanical read/write components.
* SSDs use non-volatile flash memory and have no moving mechanical parts.
* NVMe is a storage protocol commonly used over PCIe.
* M.2 is a form factor, not a synonym for NVMe.
* Storage performance depends on latency, throughput, IOPS, and workload characteristics.
* Disk controllers manage communication between operating systems and storage devices.
* SMART provides useful device health information but cannot predict every failure.
* TRIM helps SSDs manage unused logical blocks.
* Regular monitoring and verified backups are important parts of disk administration.
