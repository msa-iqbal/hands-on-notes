# Device Passthrough

Device passthrough is a virtualization technique that allows a virtual machine to access a physical hardware device directly or through a dedicated virtualization interface.

Instead of relying entirely on virtual hardware emulation, the hypervisor assigns a physical device or hardware resource to a guest virtual machine.

Device passthrough is commonly used for:

* GPU acceleration.
* High-performance networking.
* Storage controllers.
* USB devices.
* Specialized hardware.
* Hardware development and testing.

# 🗁 Device Passthrough Fundamentals

### 🖆 How Device Passthrough Works

In a traditional virtual machine, the hypervisor presents virtual devices to the guest operating system.

With device passthrough, a physical device is assigned to a specific virtual machine.

```text
Physical Hardware
       |
       v
Host Operating System / Hypervisor
       |
       v
Device Assignment
       |
       v
Virtual Machine
       |
       v
Guest Operating System
       |
       v
Device Driver
```

The guest operating system detects the assigned device and uses its appropriate driver.

### 🖆 Virtual Devices vs Passthrough Devices

| Feature | Virtual Device | Passthrough Device |
|---|---|---|
| Hardware access | Through hypervisor abstraction | Direct or near-direct |
| Hardware dependency | Lower | Higher |
| Performance | Depends on emulation or paravirtualization | Often closer to native |
| Portability | Generally higher | Often lower |
| Device sharing | Depends on implementation | Frequently exclusive |
| Configuration | Usually simpler | Requires hardware and firmware support |

### 🖆 Advantages

* Reduced virtualization overhead for supported workloads.
* Access to specialized physical hardware.
* Improved performance for certain devices.
* Access to device-specific features.
* Useful for GPU computing and high-speed networking.

### 🖆 Limitations

* Hardware compatibility requirements.
* More complex configuration.
* Potential loss of device availability to the host.
* Reduced VM portability.
* Hardware reset and isolation limitations.
* Additional operational complexity.

# 🗁 PCI Passthrough

PCI passthrough assigns a physical PCI or PCIe device to a virtual machine.

Common examples include:

* Graphics cards.
* Network interface cards.
* RAID controllers.
* Fibre Channel adapters.
* USB controllers.
* Specialized PCIe accelerators.

### 🖆 PCI Device Identification

Linux provides several commands for identifying PCI devices.

List PCI devices:

```bash
lspci
```

Display detailed information:

```bash
lspci -nn
```

Display kernel drivers associated with devices:

```bash
lspci -k
```

Example output:

```text
01:00.0 VGA compatible controller:
NVIDIA Corporation Example GPU

01:00.1 Audio device:
NVIDIA Corporation HDMI Audio Controller

02:00.0 Ethernet controller:
Intel Corporation Ethernet Controller
```

The PCI address identifies the device within the system.

Example:

```text
01:00.0
```

Its components represent:

* `01`: PCI bus.
* `00`: Device number.
* `0`: Function number.

### 🖆 PCI Device Groups

PCI devices can be grouped according to their hardware isolation capabilities.

This is especially important for IOMMU-based passthrough.

A group may contain multiple related PCI functions or devices that cannot be independently isolated by the platform.

Inspect IOMMU groups on Linux:

```bash
find /sys/kernel/iommu_groups/ -type l
```

Display group membership:

```bash
for group in /sys/kernel/iommu_groups/*; do
    echo "IOMMU Group: ${group##*/}"

    for device in "$group"/devices/*; do
        lspci -nns "${device##*/}"
    done
done
```

A suitable device assignment depends on the isolation boundaries supported by the hardware and platform.

# 🗁 IOMMU

IOMMU stands for Input-Output Memory Management Unit.

It provides address translation and memory access control for devices performing DMA operations.

IOMMU is an important component of PCI passthrough because it helps isolate device memory access between virtual machines and the host.

### 🖆 Why IOMMU Is Required

Devices commonly use Direct Memory Access (DMA) to read or write system memory without requiring the CPU to copy every byte.

Without appropriate isolation, an assigned device could potentially access memory outside its intended region.

IOMMU provides a mechanism for restricting and translating these device memory accesses.

### 🖆 IOMMU Technologies

| Technology | Platform |
|---|---|
| Intel VT-d | Intel processors and platforms |
| AMD-Vi | AMD processors and platforms |

These technologies are commonly enabled through firmware settings.

### 🖆 Verify IOMMU Support

Check CPU virtualization flags:

```bash
lscpu | grep -E 'Virtualization|VT-x|AMD-V'
```

Check kernel messages:

```bash
dmesg | grep -i -E 'iommu|dmar|amd-vi'
```

Check whether IOMMU groups exist:

```bash
ls /sys/kernel/iommu_groups/
```

The exact output depends on CPU support, firmware configuration, kernel configuration, and hardware topology.

# 🗁 Enable IOMMU on Linux

The following examples describe common Linux configuration approaches. Exact boot parameters depend on the platform and distribution.

### 🖆 Intel IOMMU

On systems using GRUB, edit:

```text
/etc/default/grub
```

Locate the kernel command-line configuration:

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet"
```

Add the Intel IOMMU parameter:

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_iommu=on"
```

Update GRUB:

```bash
sudo update-grub
```

Regenerate the initramfs when required by the distribution:

```bash
sudo update-initramfs -u -k all
```

Restart the system:

```bash
sudo reboot
```

### 🖆 AMD IOMMU

For AMD systems, use:

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet amd_iommu=on"
```

Update GRUB and restart:

```bash
sudo update-grub
sudo update-initramfs -u -k all
sudo reboot
```

Some modern kernels enable IOMMU functionality automatically when supported and configured in firmware. Explicit boot parameters are not universally necessary.

### 🖆 Verify After Reboot

Check kernel messages:

```bash
dmesg | grep -i -E 'iommu|dmar|amd-vi'
```

Check available groups:

```bash
find /sys/kernel/iommu_groups/ -type l
```

Successful IOMMU initialization and useful device isolation groups indicate that the platform has initialized the relevant functionality.

# 🗁 VFIO

VFIO is a Linux kernel framework that provides secure access to devices from userspace.

It is widely used for assigning PCI devices to virtual machines through QEMU and KVM.

### 🖆 VFIO Components

| Component | Purpose |
|---|---|
| VFIO framework | Provides userspace device access |
| VFIO PCI driver | Handles supported PCI device assignment |
| IOMMU | Controls device memory access |
| QEMU | Provides the virtual machine process |
| KVM | Provides hardware-assisted virtualization |

### 🖆 Check VFIO Modules

```bash
lsmod | grep vfio
```

Load commonly required modules:

```bash
sudo modprobe vfio
sudo modprobe vfio-pci
sudo modprobe vfio_iommu_type1
```

Module availability and naming depend on the Linux kernel version and distribution.

### 🖆 Inspect VFIO Driver Binding

Identify the PCI device:

```bash
lspci -nn
```

Inspect its driver:

```bash
lspci -k -s 01:00.0
```

A device assigned through VFIO commonly uses:

```text
Kernel driver in use: vfio-pci
```

The device should not remain bound to a conflicting host driver while being assigned to the guest.

# 🗁 PCI Passthrough with KVM and QEMU

QEMU and KVM can expose physical PCI devices to virtual machines.

Before configuring passthrough, identify the device, confirm IOMMU support, inspect its isolation group, and determine whether the host can safely release it.

### 🖆 Inspect the Target Device

Example target device:

```text
01:00.0 VGA compatible controller
```

Inspect its PCI vendor and device IDs:

```bash
lspci -nn -s 01:00.0
```

Example:

```text
01:00.0 VGA compatible controller:
[10de:1234]
```

The identifiers are examples. Use the actual values reported by the host.

### 🖆 Bind the Device to VFIO

A typical configuration binds the target PCI device to `vfio-pci`.

For example, when supported by the installed VFIO driver:

```bash
sudo modprobe vfio-pci

echo "10de 1234" | \
sudo tee /sys/bus/pci/drivers/vfio-pci/new_id
```

Replace the example vendor and device IDs with the actual identifiers.

This method may match multiple devices with the same IDs. A persistent configuration should use a method that identifies the intended device precisely.

### 🖆 Attach the Device to a VM

QEMU can attach a PCI device using its PCI host address.

Example:

```bash
qemu-system-x86_64 \
  -enable-kvm \
  -m 8G \
  -cpu host \
  -device vfio-pci,host=01:00.0 \
  -drive file=vm.qcow2,format=qcow2
```

This is a simplified example. A production VM may require firmware configuration, PCI topology adjustments, additional device functions, and other VM settings.

### 🖆 Using libvirt

Libvirt supports PCI host-device assignment through domain XML.

Example device configuration:

```xml
<hostdev mode='subsystem' type='pci' managed='yes'>
  <source>
    <address domain='0x0000'
             bus='0x01'
             slot='0x00'
             function='0x0'/>
  </source>
</hostdev>
```

Edit the VM configuration:

```bash
virsh edit vm-name
```

Place the host device configuration inside the appropriate `devices` section.

Verify the VM configuration:

```bash
virsh dumpxml vm-name
```

Start the virtual machine:

```bash
virsh start vm-name
```

# 🗁 GPU Passthrough

GPU passthrough assigns a physical graphics processing unit to a virtual machine.

It is useful for:

* 3D rendering.
* CAD applications.
* GPU-accelerated workloads.
* Video processing.
* Machine learning.
* Graphics-intensive desktop environments.

### 🖆 GPU Passthrough Requirements

Typical requirements include:

* Compatible CPU and motherboard.
* IOMMU support.
* Suitable PCIe device isolation.
* Compatible GPU and firmware.
* Guest operating system drivers.
* Appropriate hypervisor configuration.

Some GPUs expose multiple PCI functions, such as graphics and audio. These functions may need to be assigned together depending on the hardware and isolation topology.

### 🖆 GPU Passthrough Workflow

```text
Enable Firmware Virtualization Features
                 |
                 v
         Enable IOMMU
                 |
                 v
       Inspect PCI Devices
                 |
                 v
       Inspect IOMMU Groups
                 |
                 v
        Bind GPU to VFIO
                 |
                 v
      Configure Virtual Machine
                 |
                 v
       Attach GPU to Guest
                 |
                 v
       Install Guest Drivers
                 |
                 v
        Verify GPU Access
```

### 🖆 Verify GPU Inside the Guest

For NVIDIA GPUs:

```bash
nvidia-smi
```

For AMD GPUs:

```bash
lspci | grep -i -E 'vga|display'
```

Inspect available kernel drivers:

```bash
lspci -k
```

Successful device detection and appropriate driver initialization indicate that the guest can access the assigned GPU.

# 🗁 USB Passthrough

USB passthrough allows a virtual machine to access a physical USB device.

Common examples include:

* USB storage devices.
* Keyboards and mice.
* USB security keys.
* Serial adapters.
* Development boards.
* USB-based diagnostic devices.

### 🖆 USB Device Identification

List USB devices:

```bash
lsusb
```

Display detailed USB information:

```bash
lsusb -v
```

Example:

```text
Bus 001 Device 004: ID 0781:5583
SanDisk Corp. USB Flash Drive
```

The USB vendor and product IDs identify the device model.

### 🖆 USB Passthrough in VirtualBox

List available USB devices:

```bash
VBoxManage list usbhost
```

Configure a VM with an appropriate USB controller through VirtualBox settings.

Create a USB filter when automatic device attachment is required.

A USB device filter can match vendor ID, product ID, manufacturer, and other attributes.

### 🖆 USB Passthrough in KVM

QEMU can expose USB devices to a virtual machine.

Example:

```bash
qemu-system-x86_64 \
  -enable-kvm \
  -m 4G \
  -device qemu-xhci \
  -device usb-host,vendorid=0x0781,productid=0x5583 \
  -drive file=vm.qcow2,format=qcow2
```

Replace the example IDs with those reported by `lsusb`.

USB device access also depends on host permissions and device availability.

# 🗁 GPU Sharing and vGPU

Traditional PCI passthrough generally assigns a physical GPU to one virtual machine.

GPU sharing technologies allow multiple virtual machines or workloads to access GPU resources through supported hardware and software mechanisms.

### 🖆 GPU Passthrough

Characteristics:

* Assigns a physical GPU or supported device function to a guest.
* Provides direct access to the assigned hardware.
* Often requires exclusive device ownership.
* Offers strong performance for supported workloads.

### 🖆 Virtual GPU

A virtual GPU, commonly called vGPU, provides virtualized GPU resources to virtual machines.

Characteristics:

* Supports GPU resource sharing where the platform allows it.
* Requires compatible hardware and software.
* May require vendor licensing.
* Can provide centralized GPU resource management.

### 🖆 Mediated Devices

Mediated device frameworks allow a physical device to expose multiple virtual device instances.

The host driver manages the physical device and presents supported virtual instances to guests.

The exact availability and capabilities depend on the GPU vendor, device generation, and hypervisor.

# 🗁 Network Device Passthrough

Network interface passthrough assigns a physical network adapter to a virtual machine.

This can reduce networking overhead and provide direct access to supported NIC features.

### 🖆 PCI NIC Passthrough

A physical NIC can be assigned to a VM using PCI passthrough.

The guest operating system loads the appropriate network driver and manages the interface.

Advantages:

* Direct access to the physical NIC.
* Reduced host networking overhead.
* Access to hardware-specific features.
* Useful for network appliances and high-throughput workloads.

Limitations:

* The assigned interface may become unavailable to the host.
* Physical NIC sharing is limited without additional technologies.
* Migration may be more complicated.

### 🖆 SR-IOV

SR-IOV stands for Single Root I/O Virtualization.

It allows a compatible PCIe device to expose multiple virtual functions from one physical function.

Important components:

| Component | Description |
|---|---|
| Physical Function (PF) | Full-function PCIe device interface |
| Virtual Function (VF) | Lightweight virtualized device function |
| SR-IOV | PCIe capability for exposing multiple functions |

The physical function is typically managed by the host, while virtual functions can be assigned to virtual machines.

### 🖆 Check SR-IOV Capability

Inspect PCI device capabilities:

```bash
lspci -vv -s 03:00.0
```

Look for SR-IOV capability information.

Inspect available virtual functions:

```bash
ls -l /sys/bus/pci/devices/0000:03:00.0/virtfn*
```

The PCI address is an example and must be replaced with the actual device address.

### 🖆 Configure Virtual Functions

Inspect the maximum supported number of virtual functions:

```bash
cat /sys/bus/pci/devices/0000:03:00.0/sriov_totalvfs
```

Inspect currently enabled virtual functions:

```bash
cat /sys/bus/pci/devices/0000:03:00.0/sriov_numvfs
```

On a supported device, a virtual function count can be configured through sysfs.

Example:

```bash
echo 4 | \
sudo tee /sys/bus/pci/devices/0000:03:00.0/sriov_numvfs
```

This example enables four virtual functions. The actual value must not exceed the device's supported limit.

The host NIC driver and platform configuration must support this operation.

# 🗁 Device Assignment and VM Migration

Device passthrough introduces hardware dependencies that affect virtual machine migration.

### 🖆 Live Migration

Live migration moves a running VM from one host to another with minimal downtime.

A VM using a directly assigned physical device may not support ordinary live migration because the target host does not automatically have the same physical device state.

### 🖆 Migration Considerations

* Both hosts need compatible hardware.
* Device state must be migratable.
* The hypervisor must support migration for the assigned device type.
* Storage must be accessible on the destination host.
* Network configuration must be compatible.
* Vendor-specific drivers and firmware may impose restrictions.

Some mediated devices and specialized virtual functions support migration under particular platform configurations. Direct assignment should not be assumed to be migration-compatible.

# 🗁 Device Passthrough Troubleshooting

### 🖆 IOMMU Not Available

Inspect kernel messages:

```bash
dmesg | grep -i -E 'iommu|dmar|amd-vi'
```

Possible causes:

* IOMMU disabled in firmware.
* Unsupported CPU or motherboard.
* Incorrect kernel parameters.
* Kernel configuration limitations.

### 🖆 Device Bound to Host Driver

Inspect the device:

```bash
lspci -k -s 01:00.0
```

If the device is still controlled by a host driver, check the VFIO binding configuration and initialization order.

### 🖆 Device Assignment Fails

Investigate:

* IOMMU group membership.
* Device compatibility.
* PCIe topology.
* Device reset support.
* VFIO kernel messages.
* VM PCI topology.
* Guest driver compatibility.

Inspect kernel logs:

```bash
dmesg | tail -100
```

### 🖆 GPU Not Detected in Guest

Check:

* Whether all required PCI functions were assigned.
* Whether the guest supports the GPU.
* Whether the guest driver is installed.
* Whether the virtual machine firmware supports the required device configuration.
* Whether the GPU has initialized successfully.

### 🖆 USB Device Not Accessible

Check:

```bash
lsusb
```

Inspect device permissions:

```bash
ls -l /dev/bus/usb/
```

Also verify that the device is not already claimed by another VM or host process.

# 🗁 Practical Labs

### 🖆 Lab: Inspect PCI Devices

Objective: Identify PCI hardware and its current drivers.

Tasks:

* List all PCI devices.
* Identify the graphics card and network adapter.
* Inspect vendor and device IDs.
* Identify the active kernel drivers.
* Record each device's PCI address.

Commands:

```bash
lspci -nn
lspci -k
```

### 🖆 Lab: Inspect IOMMU Groups

Objective: Understand hardware isolation boundaries.

Commands:

```bash
find /sys/kernel/iommu_groups/ -type l
```

Detailed group inspection:

```bash
for group in /sys/kernel/iommu_groups/*; do
    echo "Group ${group##*/}"

    for device in "$group"/devices/*; do
        lspci -nns "${device##*/}"
    done
done
```

Tasks:

* Identify the GPU's IOMMU group.
* Check whether related devices share the group.
* Identify devices that may need to be assigned together.
* Record the isolation topology.

### 🖆 Lab: Inspect USB Devices

Objective: Identify USB devices available to the host.

Commands:

```bash
lsusb
```

```bash
lsusb -t
```

Tasks:

* Identify a USB storage device.
* Record its vendor and product IDs.
* Inspect its USB bus and port.
* Determine whether it can be assigned to a test VM.

### 🖆 Lab: Inspect SR-IOV Support

Objective: Identify whether a network adapter supports SR-IOV.

Commands:

```bash
lspci -vv
```

Inspect the adapter's sysfs directory:

```bash
ls /sys/bus/pci/devices/
```

Tasks:

* Identify the physical function.
* Inspect SR-IOV capabilities.
* Determine the maximum virtual function count.
* Check the current virtual function count.

# 🗁 Best Practices

* Verify hardware and firmware support before planning passthrough.
* Enable and validate IOMMU functionality.
* Inspect IOMMU groups before assigning devices.
* Use supported VFIO drivers and hypervisor configuration.
* Avoid assigning critical host devices without a recovery plan.
* Confirm whether all related PCI functions must be assigned together.
* Keep guest drivers compatible with the assigned hardware.
* Test device reset behavior.
* Document device ownership and PCI addresses.
* Consider migration and backup requirements before using passthrough.
* Use SR-IOV or vGPU when supported resource sharing is required.
* Validate device isolation and access permissions.

# 🗁 Summary

Device passthrough allows virtual machines to access physical hardware through direct assignment or supported device virtualization technologies.

Important concepts include:

* PCI passthrough.
* IOMMU and hardware memory isolation.
* VFIO and QEMU/KVM integration.
* GPU and USB passthrough.
* Network interface passthrough.
* SR-IOV and virtual functions.
* vGPU and mediated devices.
* Device compatibility, migration, and troubleshooting.

Device passthrough is valuable when a workload needs hardware-specific features or performance beyond conventional virtual devices.
