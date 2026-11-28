# Android Waydroid

Waydroid is a container-based compatibility layer that allows you to run a full Android environment and Android applications on a Linux desktop. It uses Linux namespaces and LXC containers rather than a traditional virtual machine, allowing Android to integrate closely with the host operating system.

Waydroid is particularly useful for running Android applications on Ubuntu and other Linux distributions while retaining access to native Linux desktop tools.

# 🗁 Key Features

* Run Android applications directly on a Linux desktop.
* Integrate Android applications with the Linux application menu.
* Use Android's native framework and system services.
* Install applications through APK files.
* Access Android through ADB.
* Configure display resolution and performance properties.
* Use hardware acceleration when supported by the host system.
* Manage Android sessions and the underlying container through system services.

# 🗁 Architecture

Waydroid uses a container-based architecture to run Android alongside the Linux host.

Its main components include:

* **LXC:** Provides container isolation and manages the Android environment.
* **Android system image:** Contains the Android operating system and framework.
* **Waydroid session:** Manages the Android user session.
* **Waydroid container service:** Controls the Android container.
* **Wayland integration:** Provides desktop display integration on supported Linux environments.
* **ADB:** Provides debugging and application management capabilities.

```mermaid
flowchart TD
    A[Linux Host] --> B[Waydroid Container]
    B --> C[Android Framework]
    C --> D[Android Applications]
    A --> E[Wayland Display Server]
    E --> F[Android Application Windows]
    A --> G[ADB Tools]
    G --> B
```

# 🗁 System Requirements

Before installing Waydroid, check the following:

* A supported Linux distribution.
* A working Wayland desktop session.
* Kernel support for required Android container features.
* Hardware virtualization is not generally required because Waydroid uses containers.
* Sufficient RAM and storage for the Android system image and applications.
* A compatible graphics driver for hardware-accelerated rendering.

Check your Linux distribution:

```bash
cat /etc/os-release
```

Check your kernel version:

```bash
uname -r
```

Check your current display session:

```bash
echo "$XDG_SESSION_TYPE"
```

A Wayland session is recommended for desktop integration.

# 🗁 Reference Guide

Official installation documentation:

<https://docs.waydro.id/usage/install-on-desktops>

Always consult the official documentation for distribution-specific installation requirements and current configuration options.

# 🗁 Install Dependencies

Install the basic packages required to add the Waydroid repository:

```bash
sudo apt update
sudo apt install curl ca-certificates -y
```

# 🗁 Add Repository

Add the official Waydroid repository:

```bash
curl -s https://repo.waydro.id | sudo bash
```

The repository setup script configures the package source for your supported distribution.

# 🗁 Install Waydroid

Update the package index and install Waydroid:

```bash
sudo apt update
sudo apt install waydroid -y
```

Verify the installation:

```bash
waydroid --version
```

# 🗁 Enable Waydroid Container

Enable and start the Waydroid container service:

```bash
sudo systemctl enable --now waydroid-container
```

Check the service status:

```bash
systemctl status waydroid-container
```

The container service manages the Android environment independently of the graphical session.

# 🗁 Initialize Waydroid

Initialize the Android system image:

```bash
sudo waydroid init
```

For a system image that includes Google applications, use:

```bash
sudo waydroid init -s GAPPS
```

The initialization process downloads and configures the required Android images.

Start the Waydroid session:

```bash
waydroid session start
```

Launch the Android interface:

```bash
waydroid show-full-ui
```

The first startup may take longer while Android completes its initial setup.

# 🗁 Start and Stop Waydroid

Start the Android session:

```bash
waydroid session start
```

Open the full Android interface:

```bash
waydroid show-full-ui
```

Stop the Android session:

```bash
waydroid session stop
```

Check the container service:

```bash
sudo systemctl status waydroid-container
```

# 🗁 Restart Waydroid

If Waydroid becomes unresponsive or configuration changes require a restart, restart its container service and session:

```bash
sudo systemctl restart waydroid-container
waydroid session stop
waydroid session start
```

If the session does not stop cleanly, close the Android interface and check the container status before starting it again.

```bash
systemctl status waydroid-container
```

# 🗁 Set Display Resolution

Waydroid allows you to configure the Android display dimensions using persistent properties.

The following examples configure the Android display resolution.

**1600 × 900 resolution:**

```bash
waydroid prop set persist.waydroid.width 1600
waydroid prop set persist.waydroid.height 900
```

**Full HD — 1920 × 1080:**

```bash
waydroid prop set persist.waydroid.width 1920
waydroid prop set persist.waydroid.height 1080
```

Restart the Waydroid session after changing the properties:

```bash
waydroid session stop
waydroid session start
```

The configured dimensions affect the Android display environment. Actual rendering behavior can also depend on the host display, compositor, and Waydroid version.

# 🗁 Check Waydroid Properties

Display the current Waydroid properties:

```bash
waydroid prop
```

Read a specific property:

```bash
waydroid prop get persist.waydroid.width
waydroid prop get persist.waydroid.height
```

# 🗁 Launch Android Applications

List available Android applications:

```bash
waydroid app list
```

Launch an application using its package name:

```bash
waydroid app launch com.android.settings
```

Open Android settings:

```bash
waydroid app launch com.android.settings
```

The package name must match an application installed in the Android environment.

# 🗁 Install APK Files

Install an Android application from an APK file:

```bash
waydroid app install application.apk
```

For example:

```bash
waydroid app install ~/Downloads/example.apk
```

List installed applications:

```bash
waydroid app list
```

Launch the newly installed application using its package name:

```bash
waydroid app launch com.example.application
```

APK compatibility depends on the Android version, CPU architecture, application requirements, and available system services.

# 🗁 Android Debug Bridge (ADB)

ADB provides a command-line interface for debugging and managing Android devices.

Install ADB:

```bash
sudo apt install adb -y
```

Connect to the Waydroid environment:

```bash
adb connect 127.0.0.1:5555
```

List connected devices:

```bash
adb devices
```

Open an Android shell:

```bash
adb shell
```

Install an APK using ADB:

```bash
adb install application.apk
```

Uninstall an application:

```bash
adb uninstall com.example.application
```

The ADB connection method and port can vary by Waydroid configuration. If the default connection does not work, consult the current Waydroid documentation and check the container's network configuration.

# 🗁 Transfer Files

Push a file from Linux into Android:

```bash
adb push example.txt /sdcard/Download/
```

Pull a file from Android to Linux:

```bash
adb pull /sdcard/Download/example.txt .
```

List files in Android storage:

```bash
adb shell ls /sdcard/Download/
```

# 🗁 Google Services

Waydroid supports different Android system image configurations.

The standard image does not necessarily include Google Play services. If an application requires Google services, initialize or configure an appropriate GAPPS image.

For a new GAPPS initialization:

```bash
sudo waydroid init -s GAPPS
```

After initialization, complete the Android setup process and configure the required Google account.

Some applications may still require device certification or additional compatibility configuration.

# 🗁 Networking

Waydroid uses the Linux host's networking environment through its container configuration.

Check the host network interfaces:

```bash
ip address
```

Check the routing table:

```bash
ip route
```

Inspect the Waydroid container:

```bash
sudo systemctl status waydroid-container
```

Test connectivity from the Android shell:

```bash
waydroid shell
```

Then run:

```bash
ping -c 4 8.8.8.8
```

If networking fails, investigate host firewall rules, DNS configuration, container networking, and VPN settings.

# 🗁 Graphics and Performance

Waydroid can use the host graphics stack for rendering. Performance depends on the GPU, graphics drivers, kernel, compositor, and Android image.

Check the host GPU:

```bash
lspci | grep -Ei 'vga|3d|display'
```

Check graphics information:

```bash
sudo apt install mesa-utils -y
glxinfo -B
```

Check Waydroid logs:

```bash
sudo journalctl -u waydroid-container -n 100 --no-pager
```

For graphical problems, verify that the host graphics drivers are installed correctly and that the current desktop session is compatible with Waydroid.

# 🗁 Troubleshooting

**Waydroid container does not start**

Check the service:

```bash
sudo systemctl status waydroid-container
```

Inspect recent logs:

```bash
sudo journalctl -u waydroid-container -n 100 --no-pager
```

**Android interface does not open**

Restart the session:

```bash
waydroid session stop
waydroid session start
waydroid show-full-ui
```

**Waydroid networking does not work**

Inspect host networking:

```bash
ip address
ip route
```

Check the container service and firewall configuration.

**Application installation fails**

Check the APK file:

```bash
file application.apk
```

Try installing it again:

```bash
waydroid app install application.apk
```

Verify that the APK supports the Android version and CPU architecture used by the installed image.

**Display resolution does not change**

Check the configured properties:

```bash
waydroid prop get persist.waydroid.width
waydroid prop get persist.waydroid.height
```

Restart the Waydroid session after changing the values.

**Waydroid becomes unresponsive**

Inspect the container logs:

```bash
sudo journalctl -u waydroid-container -n 100 --no-pager
```

Restart the container and session if necessary:

```bash
sudo systemctl restart waydroid-container
waydroid session stop
waydroid session start
```

# 🗁 Useful Commands Reference

| Task | Command |
|---|---|
| Check version | `waydroid --version` |
| Initialize Android | `sudo waydroid init` |
| Initialize GAPPS image | `sudo waydroid init -s GAPPS` |
| Start container | `sudo systemctl start waydroid-container` |
| Enable container | `sudo systemctl enable waydroid-container` |
| Check container | `systemctl status waydroid-container` |
| Start session | `waydroid session start` |
| Stop session | `waydroid session stop` |
| Open Android UI | `waydroid show-full-ui` |
| List applications | `waydroid app list` |
| Install APK | `waydroid app install application.apk` |
| Display properties | `waydroid prop` |
| Read a property | `waydroid prop get PROPERTY` |
| Open Android shell | `waydroid shell` |
| View container logs | `sudo journalctl -u waydroid-container` |

# 🗁 Security Considerations

Waydroid runs Android applications within a Linux container, but it is not a substitute for a dedicated security boundary or a separate virtual machine.

Follow these practices:

* Install applications from trusted sources.
* Review application permissions.
* Avoid installing unknown or modified APK files.
* Keep the Linux host and Waydroid system images updated.
* Avoid granting unnecessary access to host files and devices.
* Be careful when using ADB, particularly when debugging services are exposed to the network.
* Review container and application permissions before using sensitive data.

# 🗁 Practical Labs

**Lab: Install and initialize Waydroid**

1. Install the required dependencies.
2. Add the official Waydroid repository.
3. Install the Waydroid package.
4. Enable the container service.
5. Initialize the Android image.
6. Start the Android session.
7. Open the Android interface.

**Lab: Install an Android application**

1. Download a compatible APK.
2. Install it using `waydroid app install`.
3. List installed applications.
4. Identify the application's package name.
5. Launch the application.

**Lab: Configure display resolution**

1. Set the Android display width to `1600`.
2. Set the display height to `900`.
3. Restart the Waydroid session.
4. Verify the resulting display dimensions.
5. Repeat with a Full HD configuration.

**Lab: Debug Waydroid with ADB**

1. Install ADB on the Linux host.
2. Connect to the Waydroid environment.
3. List connected devices.
4. Open an Android shell.
5. Inspect Android storage.
6. Transfer a file between Linux and Android.

# 🗁 Knowledge Check

1. What is the main difference between Waydroid and a traditional Android virtual machine?
2. What role does LXC play in Waydroid?
3. Which system service manages the Waydroid container?
4. What does `sudo waydroid init` do?
5. How do you install an APK through the Waydroid CLI?
6. Which command lists installed Android applications?
7. How can you connect ADB to Waydroid?
8. Which properties control the configured Android display width and height?
9. How can you inspect Waydroid container logs?
10. Why does Waydroid benefit from a compatible Wayland desktop session?

# 🗁 Key Takeaways

* Waydroid runs Android in a Linux container rather than a traditional virtual machine.
* LXC provides the underlying container environment.
* The `waydroid-container` systemd service manages the Android container.
* Android system images must be initialized before normal use.
* APK files can be installed and applications launched through the Waydroid CLI.
* ADB provides additional debugging and file-management capabilities.
* Display dimensions can be configured through persistent Waydroid properties.
* Graphics performance and application compatibility depend on the host system and Android image.

# 🗁 Further Reading

* [Waydroid Official Documentation](https://docs.waydro.id/)
* [Waydroid Installation Guide](https://docs.waydro.id/usage/install-on-desktops)
* [Waydroid GitHub Repository](https://github.com/waydroid/waydroid)
* [Android Debug Bridge Documentation](https://developer.android.com/tools/adb)
* [LXC Documentation](https://linuxcontainers.org/lxc/documentation/)
