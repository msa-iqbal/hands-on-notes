# Power Management and Screen Lock in Linux

Linux provides power-management facilities that control how a computer consumes energy, manages hardware activity, handles battery usage, and transitions between active and inactive states.

Desktop environments such as GNOME provide graphical controls for configuring:

* Screen brightness.
* Automatic screen blanking.
* Screen locking.
* Automatic suspend.
* Battery-saving behavior.
* Power profiles.
* Laptop lid behavior.
* Power-button behavior.
* Display power management.
* Battery notifications.

Understanding Linux power management is useful for laptops, desktops, workstations, and servers.

This guide focuses on Ubuntu, GNOME, systemd, and common Linux power-management components.

# 🗁 Understanding Linux Power Management

### 🖆 What Is Power Management?

Power management is the process of controlling hardware and software activity to reduce energy consumption and manage system power states.

Typical objectives include:

* Extending laptop battery life.
* Reducing unnecessary CPU activity.
* Turning off inactive displays.
* Suspending unused systems.
* Managing processor performance.
* Controlling device power states.
* Preventing unnecessary energy consumption.

### 🖆 Linux Power Management Architecture

```text
+--------------------------------+
|        GNOME Settings          |
|  Power, Screen Lock, Brightness|
+--------------------------------+
                |
                v
+--------------------------------+
|       systemd-logind           |
|   Power Button / Lid Events    |
+--------------------------------+
                |
                v
+--------------------------------+
|        systemd-sleep           |
|    Suspend / Hibernate         |
+--------------------------------+
                |
                v
+--------------------------------+
|       Linux Kernel             |
| CPU, Devices, ACPI, Power      |
+--------------------------------+
                |
                v
+--------------------------------+
|          Hardware              |
| Battery, Display, CPU, Devices |
+--------------------------------+
```

Additional components may participate in power management, including:

* UPower.
* Power-profiles-daemon.
* TLP.
* Laptop-specific firmware.
* Desktop session services.
* Kernel device drivers.

The exact configuration depends on the distribution, hardware, and installed services.

# 🗁 Understanding System Power States

### 🖆 Active State

The computer is running normally.

Applications, services, and hardware devices can operate.

### 🖆 Screen Blank

The display is turned off after inactivity, but the computer continues running.

Background services, downloads, and network connections may continue operating.

Screen blanking is not the same as suspending the computer.

### 🖆 Suspend

Suspend places the computer into a low-power state.

Most system activity stops, while memory contents are retained so the system can resume.

On many systems, suspend uses suspend-to-RAM.

Power consumption is significantly reduced, but the system still requires power to retain memory state.

### 🖆 Hibernate

Hibernate saves the system state to persistent storage and powers down the computer.

The system can later restore its previous session.

Hibernate generally consumes no power while the computer is fully powered off.

However, it requires suitable swap or hibernation storage configuration and compatible hardware and operating-system support.

Hibernate availability varies across Linux distributions and installations.

### 🖆 Hybrid Sleep

Hybrid sleep combines suspend and hibernation.

The system saves its state to persistent storage and then enters a suspend state.

This can provide an additional recovery option if power is lost during suspend.

Support depends on the hardware and system configuration.

### 🖆 Power-Off

The computer shuts down completely.

Applications and operating-system services stop, and the system requires a normal startup to run again.

# 🗁 Configuring Power Settings in GNOME

### 🖆 Opening Power Settings

Open the GNOME Power panel:

```bash
gnome-control-center power
```

Alternatively:

1. Open **Settings**.
2. Select **Power**.

Available options depend on the computer, GNOME version, and hardware.

### 🖆 Understanding Power Settings

The Power panel may include:

| Setting | Purpose |
|---|---|
| Power Mode | Select a performance or power-saving profile |
| Screen Blank | Turn off the display after inactivity |
| Automatic Suspend | Suspend the computer after inactivity |
| Battery Status | Display remaining battery information |
| Power Button Behavior | Configure the power-button action |
| Battery Percentage | Display battery percentage |

Some settings appear only on laptops or supported hardware.

### 🖆 Configuring Screen Blank Timeout

Screen blanking controls when the display turns off after inactivity.

To configure it:

1. Open **Settings → Power**.
2. Locate **Screen Blank**.
3. Select the desired timeout.
4. Choose an appropriate value.

A shorter timeout can reduce display power consumption.

### 🖆 Configuring Automatic Suspend

Automatic suspend places the computer into a low-power state after a period of inactivity.

To configure it:

1. Open **Settings → Power**.
2. Locate **Automatic Suspend**.
3. Enable or disable the feature.
4. Select the preferred timeout when available.

Laptop installations may provide separate settings for battery and AC power.

### 🖆 Displaying Battery Percentage

On supported laptops, GNOME can display the battery percentage in the system interface.

Open the Power settings and enable the battery-percentage option when available.

The feature may also be configured through GNOME settings:

```bash
gsettings set org.gnome.desktop.interface show-battery-percentage true
```

Disable it:

```bash
gsettings set org.gnome.desktop.interface show-battery-percentage false
```

Inspect the current value:

```bash
gsettings get org.gnome.desktop.interface show-battery-percentage
```

# 🗁 Understanding Power Profiles

### 🖆 What Are Power Profiles?

Power profiles determine how the system balances performance and energy consumption.

Common profiles include:

| Profile | Purpose |
|---|---|
| Power Saver | Reduce energy consumption |
| Balanced | Balance performance and power usage |
| Performance | Prioritize performance |

Available profiles depend on hardware and the active power-management implementation.

### 🖆 Power Saver Mode

Power Saver mode attempts to reduce energy consumption.

Possible effects include:

* Reduced processor performance.
* More conservative device power management.
* Reduced background activity where supported.
* Lower energy consumption.

This profile is useful when battery life is more important than maximum performance.

### 🖆 Balanced Mode

Balanced mode provides a compromise between performance and power consumption.

It is generally suitable for everyday workloads.

### 🖆 Performance Mode

Performance mode prioritizes system responsiveness and processing capability.

It may increase:

* CPU frequency.
* Energy consumption.
* Thermal output.
* Cooling requirements.

The actual behavior depends on the processor, firmware, kernel, and power-management driver.

### 🖆 Inspecting Power Profiles

On systems using Power-profiles-daemon, install its command-line utility if needed:

```bash
sudo apt update
sudo apt install power-profiles-daemon
```

Check service status:

```bash
systemctl status power-profiles-daemon
```

List available profiles:

```bash
powerprofilesctl list
```

Display the active profile:

```bash
powerprofilesctl get
```

### 🖆 Changing Power Profiles

Enable Power Saver:

```bash
powerprofilesctl set power-saver
```

Enable Balanced:

```bash
powerprofilesctl set balanced
```

Enable Performance:

```bash
powerprofilesctl set performance
```

A profile may be unavailable on systems whose hardware or firmware does not support it.

# 🗁 Managing Screen Lock

### 🖆 Understanding Screen Lock

Screen locking protects an active desktop session from unauthorized interaction.

When a session is locked:

* The desktop becomes inaccessible without authentication.
* Running applications generally continue operating.
* Background tasks may continue.
* The user must authenticate to return to the session.

Screen locking is different from suspending or shutting down the computer.

### 🖆 Opening Screen Lock Settings

Open GNOME Privacy settings:

```bash
gnome-control-center privacy
```

Depending on the GNOME version, screen-lock settings may appear under:

**Settings → Privacy & Security → Screen Lock**

### 🖆 Configuring Automatic Screen Lock

GNOME can lock the session automatically after a configured period.

To configure it:

1. Open the Privacy or Screen Lock settings.
2. Enable automatic screen locking.
3. Select the preferred delay.
4. Configure lock behavior after the screen blanks, if available.

### 🖆 Enabling Screen Lock

Use:

```bash
gsettings set org.gnome.desktop.screensaver lock-enabled true
```

Disable automatic screen locking:

```bash
gsettings set org.gnome.desktop.screensaver lock-enabled false
```

Inspect the current value:

```bash
gsettings get org.gnome.desktop.screensaver lock-enabled
```

### 🖆 Configuring Automatic Lock Delay

Set the inactivity delay to 300 seconds:

```bash
gsettings set org.gnome.desktop.screensaver lock-delay 300
```

Inspect the current delay:

```bash
gsettings get org.gnome.desktop.screensaver lock-delay
```

The lock delay is an additional delay after the screen becomes inactive or blank, depending on the session behavior.

### 🖆 Configuring Screen Blank Timeout

Set the screen blank timeout to five minutes:

```bash
gsettings set org.gnome.desktop.session idle-delay 300
```

Disable automatic screen blanking:

```bash
gsettings set org.gnome.desktop.session idle-delay 0
```

Inspect the current value:

```bash
gsettings get org.gnome.desktop.session idle-delay
```

### 🖆 Locking the Session Manually

Use the keyboard shortcut:

```text
Super + L
```

You can also use:

```bash
loginctl lock-session
```

The command requests the current session to be locked.

# 🗁 Configuring Power Button and Laptop Lid Behavior

### 🖆 Understanding systemd-logind

`systemd-logind` manages user sessions and several hardware-related power events.

It can handle:

* Power-button events.
* Suspend-button events.
* Hibernate-button events.
* Laptop lid events.
* Session tracking.
* Seat management.

Check its status:

```bash
systemctl status systemd-logind
```

### 🖆 Inspecting the logind Configuration

The main configuration file is:

```text
/etc/systemd/logind.conf
```

Inspect it:

```bash
sudo nano /etc/systemd/logind.conf
```

The file may contain commented defaults and configuration options.

### 🖆 Understanding Power Button Actions

The `HandlePowerKey` setting controls the action taken when the physical power button is pressed.

Common values include:

| Value | Action |
|---|---|
| poweroff | Shut down the system |
| reboot | Restart the system |
| suspend | Suspend the system |
| hibernate | Hibernate the system |
| lock | Lock the session |
| ignore | Ignore the event |
| kexec | Restart using kexec, where supported |

Example configuration:

```ini
[Login]
HandlePowerKey=poweroff
```

Actual behavior may also depend on desktop-session handling and hardware configuration.

### 🖆 Configuring Laptop Lid Behavior

The `HandleLidSwitch` setting controls the action when a laptop lid is closed.

Example:

```ini
[Login]
HandleLidSwitch=suspend
```

Other related settings include:

```ini
HandleLidSwitchExternalPower=suspend
HandleLidSwitchDocked=ignore
```

These settings can provide different behavior depending on whether the laptop is connected to external power or a docking station.

### 🖆 Applying logind Configuration

After changing the configuration, restart the service:

```bash
sudo systemctl restart systemd-logind
```

Restarting `systemd-logind` can affect active desktop sessions. Apply configuration changes carefully, especially on a remote or production system.

### 🖆 Understanding logind Configuration Overrides

Configuration can also be supplied through drop-in files:

```text
/etc/systemd/logind.conf.d/
```

For example:

```bash
sudo mkdir -p /etc/systemd/logind.conf.d
sudo nano /etc/systemd/logind.conf.d/10-power-management.conf
```

Add:

```ini
[Login]
HandleLidSwitch=suspend
```

Drop-in files make it easier to maintain local configuration separately from the main configuration file.

# 🗁 Managing Suspend and Hibernate

### 🖆 Checking Supported Sleep States

Inspect the kernel's available sleep states:

```bash
cat /sys/power/state
```

Common values include:

```text
freeze mem disk
```

Their meaning is:

* `freeze`: Suspend-to-idle.
* `mem`: Suspend-to-RAM or another platform-supported suspend mode.
* `disk`: Hibernation.

The exact supported states depend on the kernel and hardware.

### 🖆 Checking Sleep Configuration

Use:

```bash
systemctl status systemd-suspend.service
```

Inspect available systemd sleep services:

```bash
systemctl list-unit-files | grep -E 'suspend|hibernate|sleep'
```

The presence of a service unit does not guarantee that the hardware supports the corresponding sleep state.

### 🖆 Suspending the Computer

Use:

```bash
systemctl suspend
```

The system enters its configured suspend state.

### 🖆 Hibernating the Computer

Use:

```bash
systemctl hibernate
```

This requests hibernation.

Successful hibernation requires compatible hardware, kernel support, and correctly configured resume storage.

### 🖆 Hybrid Sleep

Request hybrid sleep:

```bash
systemctl hybrid-sleep
```

This combines a hibernation image with a suspend state when supported.

### 🖆 Inspecting Suspend Events

Inspect recent system logs:

```bash
journalctl -b | grep -iE 'suspend|resume|hibernate'
```

Inspect the previous boot when investigating a failed resume:

```bash
journalctl -b -1 | grep -iE 'suspend|resume|hibernate'
```

# 🗁 Managing Battery Information

### 🖆 Understanding UPower

UPower is a system service that provides power-device information.

It can expose information about:

* Laptop batteries.
* AC power adapters.
* Battery charge level.
* Battery capacity.
* Charging state.
* Power-device availability.

GNOME commonly uses UPower to display battery information.

### 🖆 Checking UPower Status

```bash
systemctl status upower
```

### 🖆 Listing Power Devices

Use:

```bash
upower -e
```

This lists available power-device object paths.

### 🖆 Inspecting Battery Information

Use:

```bash
upower -i /org/freedesktop/UPower/devices/battery_BAT0
```

The device path may differ on your computer.

A more convenient approach is to inspect the available devices first and then pass the battery path returned by `upower -e`.

### 🖆 Checking Battery Information Through sysfs

Linux exposes battery information through:

```text
/sys/class/power_supply/
```

List available power devices:

```bash
ls /sys/class/power_supply/
```

Inspect battery information:

```bash
for file in /sys/class/power_supply/BAT0/*; do
    [ -f "$file" ] && printf '%s: ' "$(basename "$file")" && cat "$file"
done
```

Replace `BAT0` with the actual battery directory.

### 🖆 Understanding Battery Health

Battery health describes the remaining usable capacity compared with the battery's original design capacity.

A simplified calculation is:

```text
Battery Health (%) =
    (Full Charge Capacity / Design Capacity) × 100
```

For example:

```text
Design Capacity:      60,000 mWh
Full Charge Capacity: 48,000 mWh

Battery Health = 80%
```

Actual battery reporting varies by hardware and firmware.

### 🖆 Inspecting Battery Information with upower

Use:

```bash
upower -d
```

Look for properties such as:

* `energy-full`.
* `energy-full-design`.
* `percentage`.
* `state`.
* `time-to-empty`.

These values are useful for monitoring battery condition and charging behavior.

# 🗁 Configuring Power Management with TLP

### 🖆 Understanding TLP

TLP is an advanced Linux power-management utility.

It can apply power-saving settings to:

* CPU frequency and energy policies.
* PCIe devices.
* USB devices.
* Wi-Fi power management.
* Storage devices.
* Radio devices.

TLP is especially useful on laptops.

It is not necessary on every system.

### 🖆 Installing TLP

Install the package:

```bash
sudo apt update
sudo apt install tlp
```

Enable and start the service:

```bash
sudo systemctl enable --now tlp
```

### 🖆 Checking TLP Status

```bash
sudo tlp-stat -s
```

Inspect the configuration:

```bash
sudo tlp-stat -c
```

Inspect battery information:

```bash
sudo tlp-stat -b
```

### 🖆 Understanding TLP Configuration

The primary configuration file is:

```text
/etc/tlp.conf
```

Additional configuration may be stored in:

```text
/etc/tlp.d/
```

Edit the configuration:

```bash
sudo nano /etc/tlp.conf
```

The available options depend on the installed TLP version.

### 🖆 Understanding Power-Management Conflicts

TLP and Power-profiles-daemon can manage overlapping power policies.

Running multiple power-management tools without understanding their responsibilities may cause conflicting behavior.

Ubuntu desktop installations commonly use Power-profiles-daemon.

Choose a suitable power-management approach for the system instead of blindly enabling every available tool.

# 🗁 Managing CPU Power and Performance

### 🖆 Understanding CPU Frequency Scaling

Modern processors adjust their operating frequency according to workload, thermal conditions, firmware policy, and power configuration.

This is called CPU frequency scaling.

Lower frequencies can reduce energy consumption, while higher frequencies can improve processing performance.

### 🖆 Inspecting CPU Frequency Information

Install the CPU information utility if needed:

```bash
sudo apt update
sudo apt install linux-tools-common
```

Inspect processor frequency information where supported:

```bash
lscpu
```

Inspect CPU frequency-related kernel interfaces:

```bash
ls /sys/devices/system/cpu/cpu0/cpufreq/
```

The directory may not exist when the platform uses a different frequency-management interface.

### 🖆 Inspecting CPU Frequency Policies

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_driver
```

Inspect the current frequency:

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq
```

Inspect the available governors:

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_governors
```

Not every CPU driver exposes the same governor options.

### 🖆 Understanding CPU Governors

Common CPU frequency governors include:

| Governor | Purpose |
|---|---|
| performance | Prefer higher CPU frequencies |
| powersave | Prefer lower CPU frequencies |
| schedutil | Adjust frequency based on scheduler utilization |
| ondemand | Increase frequency according to processor load |
| conservative | Increase frequency more gradually |

The available governors depend on the CPU scaling driver and kernel configuration.

### 🖆 Understanding Modern CPU Frequency Drivers

Modern Intel and AMD processors may use hardware-managed frequency scaling.

For example:

* Intel `intel_pstate`.
* AMD `amd-pstate`.

In these configurations, traditional governor behavior may differ from older CPU frequency drivers.

Power profiles and firmware may also influence processor performance.

# 🗁 Configuring Display Power Management

### 🖆 Understanding Display Power Management

Display power management reduces energy consumption by turning off or reducing the activity of a display.

Desktop systems may use display power-management mechanisms provided by the graphical session, compositor, or hardware.

### 🖆 Understanding DPMS

DPMS stands for Display Power Management Signaling.

It historically provides display power states such as:

* Standby.
* Suspend.
* Off.

Support and configuration depend on the display server and graphics environment.

### 🖆 Inspecting DPMS on X11

On X11 sessions, install the X11 utilities if needed:

```bash
sudo apt install x11-xserver-utils
```

Inspect DPMS information:

```bash
xset q
```

Enable DPMS:

```bash
xset +dpms
```

Disable DPMS:

```bash
xset -dpms
```

These commands apply to X11 sessions. They are not a general GNOME Wayland configuration method.

### 🖆 Configuring Display Timeout

GNOME manages display blanking through session settings.

Inspect the current timeout:

```bash
gsettings get org.gnome.desktop.session idle-delay
```

Set a five-minute timeout:

```bash
gsettings set org.gnome.desktop.session idle-delay 300
```

Set a ten-minute timeout:

```bash
gsettings set org.gnome.desktop.session idle-delay 600
```

Disable automatic blanking:

```bash
gsettings set org.gnome.desktop.session idle-delay 0
```

# 🗁 Configuring Power Button and Screen Lock Behavior

### 🖆 Understanding Lock and Suspend Differences

Screen lock and suspend solve different problems.

| Feature | Screen Lock | Suspend |
|---|---|---|
| Protects desktop session | Yes | Usually requires authentication on resume |
| Stops normal application activity | No | Most activity pauses |
| Reduces system power usage | Minimal | Significant |
| Maintains running applications | Yes | Yes |
| Requires hardware sleep support | No | Yes |

A computer can lock its screen without suspending.

### 🖆 Locking Before Suspend

GNOME and systemd may coordinate session locking with suspend.

Inspect relevant settings:

```bash
gsettings get org.gnome.desktop.screensaver lock-enabled
```

For a manual lock:

```bash
loginctl lock-session
```

The exact lock-before-suspend behavior depends on the desktop session and system configuration.

### 🖆 Configuring Lock on Suspend

GNOME typically integrates screen locking with its session and power-management behavior.

Inspect the screen-lock settings in:

**Settings → Privacy & Security → Screen Lock**

Verify that automatic locking is enabled if the computer should require authentication after inactivity or suspend.

# 🗁 Troubleshooting Power Management

### 🖆 Computer Does Not Suspend

Possible causes include:

* Applications or services inhibiting sleep.
* Unsupported hardware.
* Kernel driver problems.
* Firmware limitations.
* External device activity.
* Incorrect systemd configuration.

Inspect sleep inhibitors:

```bash
systemd-inhibit --list
```

Inspect recent logs:

```bash
journalctl -b | grep -iE 'suspend|sleep|inhibit'
```

### 🖆 Computer Suspends but Does Not Resume

Possible causes include:

* Graphics-driver problems.
* Kernel bugs.
* Firmware incompatibility.
* USB device issues.
* Hardware-specific suspend limitations.

Inspect previous boot logs:

```bash
journalctl -b -1 | grep -iE 'resume|suspend|drm|error'
```

Also inspect kernel messages:

```bash
journalctl -k -b -1
```

### 🖆 Laptop Battery Drains Quickly

Investigate:

* High CPU utilization.
* Background applications.
* Display brightness.
* Wireless-device activity.
* Power profiles.
* Battery health.
* External peripherals.

Useful commands:

```bash
powerprofilesctl get
```

```bash
upower -d
```

```bash
top
```

### 🖆 Automatic Screen Lock Does Not Work

Inspect the relevant settings:

```bash
gsettings get org.gnome.desktop.screensaver lock-enabled
```

```bash
gsettings get org.gnome.desktop.screensaver lock-delay
```

```bash
gsettings get org.gnome.desktop.session idle-delay
```

Confirm that automatic locking is enabled in GNOME Settings.

### 🖆 Laptop Does Not Suspend When the Lid Is Closed

Inspect the logind configuration:

```bash
grep -E 'HandleLidSwitch|LidSwitch' /etc/systemd/logind.conf
```

Inspect configuration drop-ins:

```bash
ls -la /etc/systemd/logind.conf.d/
```

Also check whether desktop-session power management or docking behavior overrides the expected action.

### 🖆 Power Profile Command Is Unavailable

Check whether Power-profiles-daemon is installed:

```bash
systemctl status power-profiles-daemon
```

Check whether its command is available:

```bash
command -v powerprofilesctl
```

Install the package when appropriate:

```bash
sudo apt install power-profiles-daemon
```

Do not install or enable it blindly if another power-management tool is already controlling the system.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Power Devices

Run:

```bash
upower -e
```

Identify the battery and AC power adapter.

Inspect the battery:

```bash
upower -d
```

Record:

* Battery percentage.
* Charging state.
* Full charge capacity.
* Design capacity.
* Estimated remaining time.

### 🖆 Exercise: Configure Screen Blank Timeout

Inspect the current timeout:

```bash
gsettings get org.gnome.desktop.session idle-delay
```

Set the timeout to five minutes:

```bash
gsettings set org.gnome.desktop.session idle-delay 300
```

Verify the result:

```bash
gsettings get org.gnome.desktop.session idle-delay
```

### 🖆 Exercise: Configure Screen Lock

Enable automatic locking:

```bash
gsettings set org.gnome.desktop.screensaver lock-enabled true
```

Inspect the current configuration:

```bash
gsettings get org.gnome.desktop.screensaver lock-enabled
```

Test manual locking:

```bash
loginctl lock-session
```

### 🖆 Exercise: Inspect Power Profiles

Run:

```bash
powerprofilesctl list
```

Inspect the active profile:

```bash
powerprofilesctl get
```

If available, switch to Power Saver:

```bash
powerprofilesctl set power-saver
```

Return to Balanced:

```bash
powerprofilesctl set balanced
```

### 🖆 Exercise: Inspect Suspend Support

Run:

```bash
cat /sys/power/state
```

Inspect available systemd sleep units:

```bash
systemctl list-unit-files | grep -E 'suspend|hibernate'
```

Identify which power states are exposed by your system.

### 🖆 Exercise: Inspect Sleep Inhibitors

Run:

```bash
systemd-inhibit --list
```

Identify processes that may prevent automatic suspend or other power-management actions.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the difference between screen blanking and suspend?
2. What happens during hibernation?
3. What is the role of systemd-logind?
4. What is UPower?
5. What are CPU frequency governors?
6. What is Power-profiles-daemon?
7. What is the purpose of TLP?
8. Which command displays available power profiles?
9. How can you manually lock a GNOME session?
10. Which configuration file controls logind power-button behavior?
11. What is the difference between `HandleLidSwitch` and `HandleLidSwitchExternalPower`?
12. Which command displays processes inhibiting system sleep?
13. Why might hibernation fail even when the `systemctl hibernate` command exists?
14. How can you inspect battery information from the terminal?

### 🖆 Answers

1. Screen blanking turns off the display while the computer continues running; suspend places the computer into a low-power state.
2. The system saves its state to persistent storage and powers down.
3. systemd-logind manages user sessions and hardware-related power events.
4. UPower provides information about batteries and other power devices.
5. CPU frequency governors determine or influence how processor frequency responds to workload and power policies.
6. Power-profiles-daemon manages available system power profiles.
7. TLP provides advanced laptop power-management policies.
8. `powerprofilesctl list`.
9. `loginctl lock-session`.
10. `/etc/systemd/logind.conf`.
11. `HandleLidSwitch` controls the general lid action, while `HandleLidSwitchExternalPower` controls behavior when external power is connected.
12. `systemd-inhibit --list`.
13. Hibernation requires compatible hardware, kernel support, and correctly configured resume storage.
14. Use `upower -d` or inspect `/sys/class/power_supply/`.

# 🗁 Key Takeaways

* Linux power management controls system energy consumption and hardware activity.
* GNOME provides graphical controls for power profiles, screen blanking, automatic suspend, and battery behavior.
* Screen locking protects the desktop session without necessarily suspending the computer.
* systemd-logind manages power-button events, laptop lid events, and user sessions.
* systemd provides commands for suspend, hibernate, and hybrid sleep.
* UPower exposes battery and power-device information.
* Power-profiles-daemon provides performance and energy-saving profiles.
* TLP provides additional power-management controls for supported systems.
* CPU frequency scaling helps balance processor performance and energy consumption.
* Troubleshooting should examine sleep inhibitors, service logs, hardware support, and configuration settings.

# 🗁 Further Reading

* [systemd-logind Documentation](https://www.freedesktop.org/software/systemd/man/latest/logind.conf.html)
* [systemd-sleep Documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd-sleep.conf.html)
* [UPower Documentation](https://upower.freedesktop.org/docs/)
* [Power-profiles-daemon](https://gitlab.freedesktop.org/upower/power-profiles-daemon)
* [TLP Documentation](https://linrunner.de/tlp/)
* [GNOME Help](https://help.gnome.org/)
* [Ubuntu Documentation](https://help.ubuntu.com/)
