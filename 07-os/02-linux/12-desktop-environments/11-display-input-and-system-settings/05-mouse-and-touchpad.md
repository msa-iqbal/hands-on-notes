# Mouse and Touchpad Configuration in Linux

Mouse and touchpad configuration controls how pointing devices interact with the Linux desktop environment.

Linux supports a wide range of pointing devices, including:

* USB wired mice.
* Wireless mice.
* Bluetooth mice.
* Laptop touchpads.
* Touchscreen input devices.
* Trackballs.
* Graphics tablets.
* Multi-touch trackpads.

Desktop environments such as GNOME, KDE Plasma, Xfce, and Cinnamon provide graphical tools for configuring pointing-device behavior.

This guide focuses on configuring mouse and touchpad settings in Linux, particularly Ubuntu with GNOME.

# 🗁 Understanding Pointing Devices

### 🖆 Mouse

A mouse is an external pointing device that detects physical movement and translates it into pointer movement on the screen.

Common mouse features include:

* Left and right buttons.
* Scroll wheel.
* Middle-click.
* Adjustable pointer speed.
* Programmable additional buttons.
* Wireless connectivity.

### 🖆 Touchpad

A touchpad is a touch-sensitive pointing surface commonly integrated into laptops.

It supports operations such as:

* Single-finger pointer movement.
* Single-finger tapping.
* Two-finger scrolling.
* Two-finger right-click.
* Pinch-to-zoom.
* Multi-finger gestures.

The available gestures depend on the touchpad hardware, kernel driver, desktop environment, and session type.

### 🖆 Mouse vs. Touchpad

| Feature | Mouse | Touchpad |
|---|---|---|
| Pointer movement | Physical movement | Finger movement |
| Clicking | Physical buttons | Physical buttons or tapping |
| Scrolling | Scroll wheel | Finger gestures |
| Multi-touch | Usually unavailable | Supported by many devices |
| Portability | External device | Usually integrated into laptop |
| Configuration | Desktop settings and device tools | Desktop settings and gesture support |

# 🗁 Configuring Mouse Settings in GNOME

### 🖆 Opening Mouse Settings

On Ubuntu GNOME:

1. Open **Settings**.
2. Navigate to **Mouse & Touchpad** or the corresponding pointing-device section.
3. Locate the mouse configuration options.
4. Adjust the settings according to your preference.

The exact section name and available options depend on the GNOME version.

### 🖆 Adjusting Mouse Pointer Speed

Pointer speed controls how far the cursor moves in response to physical mouse movement.

To change it:

1. Open **Settings**.
2. Navigate to the mouse settings.
3. Locate **Mouse Speed**.
4. Move the slider.
5. Test the pointer movement.

A higher speed generally moves the pointer farther for the same physical movement.

### 🖆 Changing Mouse Handedness

Some users prefer using the mouse with their left hand.

To change the button arrangement:

1. Open mouse settings.
2. Locate the **Primary Button** option.
3. Select **Left** or **Right**.
4. Test the mouse buttons.

When the primary button is changed, the expected left-click and right-click behavior is reversed.

### 🖆 Enabling Natural Scrolling

Natural scrolling changes the direction in which content moves when using the scroll wheel.

With natural scrolling enabled, moving the wheel downward generally moves the document content downward, following the movement convention used by touchscreens.

To configure it:

1. Open mouse settings.
2. Locate **Natural Scrolling**.
3. Enable or disable the option.

The exact behavior can vary between mouse drivers and desktop environments.

# 🗁 Configuring Touchpad Settings in GNOME

### 🖆 Opening Touchpad Settings

On Ubuntu GNOME:

1. Open **Settings**.
2. Navigate to **Mouse & Touchpad** or the pointing-device settings section.
3. Locate the **Touchpad** options.
4. Configure the available settings.

### 🖆 Enabling or Disabling the Touchpad

The touchpad can be disabled when using an external mouse.

To disable it:

1. Open touchpad settings.
2. Locate the touchpad enable option.
3. Turn it off.

Enable it again when you need to use the laptop touchpad.

Some laptops also provide a dedicated keyboard shortcut for enabling or disabling the touchpad.

### 🖆 Adjusting Touchpad Speed

Touchpad speed controls how quickly the pointer moves in response to finger movement.

To adjust it:

1. Open touchpad settings.
2. Locate **Touchpad Speed**.
3. Move the slider.
4. Test the pointer movement.

A higher speed can reduce the amount of finger movement needed to move the pointer across the screen.

### 🖆 Enabling Tap to Click

Tap to Click allows users to click by briefly touching the touchpad instead of physically pressing its button.

To enable it:

1. Open touchpad settings.
2. Locate **Tap to Click**.
3. Enable the option.

Common tap gestures include:

| Gesture | Typical action |
|---|---|
| One-finger tap | Primary click |
| Two-finger tap | Secondary click |
| Two-finger movement | Scrolling |

Exact behavior depends on the touchpad configuration.

### 🖆 Configuring Two-Finger Scrolling

Two-finger scrolling allows users to scroll through documents and web pages by moving two fingers vertically or horizontally across the touchpad.

To configure it:

1. Open touchpad settings.
2. Locate the scrolling options.
3. Enable two-finger scrolling if available.
4. Test vertical and horizontal movement.

### 🖆 Configuring Natural Scrolling

Natural scrolling changes the direction of touchpad scrolling.

For example:

* Moving two fingers upward can move the document upward.
* Moving two fingers downward can move the document downward.

Enable or disable the option according to your preference.

### 🖆 Configuring Click Methods

Touchpads can support different clicking methods:

* Tap to Click.
* Physical button clicking.
* Click zones.
* Two-finger secondary clicking.

Some touchpads use the bottom-left and bottom-right areas of the surface as physical click zones.

The available methods depend on the hardware and driver.

# 🗁 Managing Mouse and Touchpad with gsettings

GNOME stores many pointing-device preferences in GSettings.

### 🖆 Inspecting Mouse Settings

List the available mouse settings:

```bash
gsettings list-recursively org.gnome.desktop.peripherals.mouse
```

### 🖆 Inspecting Touchpad Settings

```bash
gsettings list-recursively org.gnome.desktop.peripherals.touchpad
```

### 🖆 Reading Mouse Speed

```bash
gsettings get org.gnome.desktop.peripherals.mouse speed
```

The value is typically represented as a floating-point number between the supported minimum and maximum values.

### 🖆 Changing Mouse Speed

For example:

```bash
gsettings set org.gnome.desktop.peripherals.mouse speed 0.5
```

Adjust the value according to the supported range and your preference.

### 🖆 Reading Touchpad Speed

```bash
gsettings get org.gnome.desktop.peripherals.touchpad speed
```

### 🖆 Changing Touchpad Speed

```bash
gsettings set org.gnome.desktop.peripherals.touchpad speed 0.4
```

### 🖆 Enabling Tap to Click

```bash
gsettings set org.gnome.desktop.peripherals.touchpad tap-to-click true
```

### 🖆 Disabling Tap to Click

```bash
gsettings set org.gnome.desktop.peripherals.touchpad tap-to-click false
```

### 🖆 Enabling Natural Scrolling

For the touchpad:

```bash
gsettings set org.gnome.desktop.peripherals.touchpad natural-scroll true
```

For the mouse:

```bash
gsettings set org.gnome.desktop.peripherals.mouse natural-scroll true
```

### 🖆 Disabling Natural Scrolling

For the touchpad:

```bash
gsettings set org.gnome.desktop.peripherals.touchpad natural-scroll false
```

For the mouse:

```bash
gsettings set org.gnome.desktop.peripherals.mouse natural-scroll false
```

### 🖆 Configuring Mouse Handedness

Set the primary button to the left:

```bash
gsettings set org.gnome.desktop.peripherals.mouse left-handed false
```

Set the primary button to the right:

```bash
gsettings set org.gnome.desktop.peripherals.mouse left-handed true
```

The touchpad has a separate handedness setting:

```bash
gsettings set org.gnome.desktop.peripherals.touchpad left-handed true
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.peripherals.touchpad left-handed
```

### 🖆 Resetting Mouse and Touchpad Settings

Reset the mouse schema settings individually:

```bash
gsettings reset-recursively org.gnome.desktop.peripherals.mouse
```

Reset the touchpad schema settings:

```bash
gsettings reset-recursively org.gnome.desktop.peripherals.touchpad
```

These commands restore schema defaults for the respective settings. They do not reinstall drivers or change hardware configuration.

# 🗁 Understanding libinput

### 🖆 What Is libinput?

`libinput` is a library that handles input devices for Linux desktop environments and display servers.

It provides a common interface for processing input from:

* Mice.
* Touchpads.
* Keyboards.
* Touchscreens.
* Trackballs.
* Tablets.

It handles operations such as:

* Pointer movement.
* Button events.
* Scrolling.
* Touchpad gestures.
* Palm detection.
* Device-specific input behavior.

### 🖆 Understanding the Input Stack

A simplified Linux input-processing path looks like this:

```text
+----------------------+
|   Physical Device    |
| Mouse / Touchpad     |
+----------------------+
           |
           v
+----------------------+
|     Linux Kernel     |
|   Input Subsystem    |
+----------------------+
           |
           v
+----------------------+
|       libinput       |
|  Input Processing    |
+----------------------+
           |
           v
+----------------------+
| Display Server       |
| Wayland / X11        |
+----------------------+
           |
           v
+----------------------+
| Desktop Environment  |
| GNOME / KDE / Xfce   |
+----------------------+
           |
           v
+----------------------+
|     Applications     |
+----------------------+
```

The exact implementation depends on the display server and desktop environment.

### 🖆 Installing libinput Tools

On Ubuntu:

```bash
sudo apt update
sudo apt install libinput-tools
```

### 🖆 Listing Input Devices

Run:

```bash
sudo libinput list-devices
```

Example output:

```text
Device:           Logitech USB Optical Mouse
Kernel:           /dev/input/event5
Group:            2
Capabilities:     pointer
```

A touchpad may appear with capabilities such as pointer and gesture support.

### 🖆 Monitoring Input Events

To monitor device events:

```bash
sudo libinput debug-events
```

Move the mouse, click buttons, or use the touchpad to observe the generated events.

Press `Ctrl + C` to stop monitoring.

This command is useful for determining whether Linux detects physical input correctly.

### 🖆 Monitoring a Specific Device

First list the devices:

```bash
sudo libinput list-devices
```

Then identify the corresponding event device.

You can inspect kernel input devices with:

```bash
cat /proc/bus/input/devices
```

For more detailed device event inspection, use:

```bash
sudo evtest
```

Install it if necessary:

```bash
sudo apt install evtest
```

Select the relevant input device and observe its events.

# 🗁 Mouse and Touchpad Configuration with X11

### 🖆 Understanding xinput

`xinput` is a command-line utility for inspecting and configuring input devices in X11 sessions.

It can display:

* Connected input devices.
* Device identifiers.
* Device properties.
* Pointer-related configuration.
* Device enablement state.

It is not a general replacement for Wayland input-management tools.

### 🖆 Installing xinput

```bash
sudo apt update
sudo apt install xinput
```

### 🖆 Listing Input Devices

```bash
xinput list
```

Example output:

```text
⎡ Virtual core pointer
⎜   ↳ USB Optical Mouse
⎜   ↳ ELAN Touchpad
```

### 🖆 Inspecting Device Properties

```bash
xinput list-props "ELAN Touchpad"
```

Replace the device name with the one shown on your system.

### 🖆 Disabling a Touchpad in X11

Identify the device name or ID:

```bash
xinput list
```

Disable it:

```bash
xinput disable "ELAN Touchpad"
```

Enable it again:

```bash
xinput enable "ELAN Touchpad"
```

These commands are intended for X11 sessions. The desktop environment or input stack may override manually configured device properties.

### 🖆 Checking the Current Session

```bash
echo "$XDG_SESSION_TYPE"
```

If the output is `wayland`, use the desktop environment's settings rather than relying on `xinput` to configure physical input devices.

# 🗁 Mouse and Touchpad Gestures

### 🖆 Common Touchpad Gestures

Modern touchpads may support several multi-finger gestures.

| Gesture | Typical action |
|---|---|
| One-finger movement | Move pointer |
| One-finger tap | Primary click |
| Two-finger tap | Secondary click |
| Two-finger movement | Scroll |
| Pinch in or out | Zoom |
| Three-finger swipe | Workspace or overview navigation, depending on environment |
| Four-finger swipe | Additional workspace or overview actions, depending on environment |

Not all gestures are supported by every device or desktop environment.

### 🖆 GNOME Gesture Support

GNOME supports touchpad gestures for desktop navigation.

Common examples include:

* Three-finger or four-finger workspace navigation, depending on GNOME version and configuration.
* Gestures for opening the Activities Overview.
* Pinch gestures in supported applications.

Gesture behavior can vary across GNOME versions and Wayland or X11 sessions.

### 🖆 Advanced Gesture Customization

For advanced gesture customization, users may investigate third-party tools such as:

* `libinput-gestures`.
* `touchegg`.
* Desktop-environment-specific gesture extensions.

These tools have different requirements and compatibility limitations.

Avoid installing multiple gesture managers that attempt to handle the same gestures simultaneously.

# 🗁 Configuring Scroll Behavior

### 🖆 Natural Scrolling

Natural scrolling changes the direction of scrolling.

Enable it through GNOME Settings or GSettings.

Inspect the current mouse setting:

```bash
gsettings get org.gnome.desktop.peripherals.mouse natural-scroll
```

Inspect the touchpad setting:

```bash
gsettings get org.gnome.desktop.peripherals.touchpad natural-scroll
```

### 🖆 Scroll Speed

Scroll speed controls are not exposed consistently across all GNOME versions and input devices.

Some mice support hardware-level scroll configuration, while applications may provide their own scrolling preferences.

For advanced configuration, inspect the available device properties and desktop-environment settings.

# 🗁 Bluetooth and Wireless Mouse Devices

### 🖆 Connecting a Bluetooth Mouse

To connect a Bluetooth mouse:

1. Enable Bluetooth on the computer.
2. Put the mouse into pairing mode.
3. Open **Settings → Bluetooth**.
4. Locate the mouse.
5. Select it.
6. Complete pairing.

### 🖆 Checking Bluetooth Status

Use:

```bash
bluetoothctl
```

Inside the interactive prompt:

```text
power on
agent on
default-agent
scan on
```

Identify the mouse's Bluetooth address.

Pair with it:

```text
pair AA:BB:CC:DD:EE:FF
```

Connect:

```text
connect AA:BB:CC:DD:EE:FF
```

Trust the device if appropriate:

```text
trust AA:BB:CC:DD:EE:FF
```

Replace the example address with the actual device address.

Exit:

```text
exit
```

### 🖆 Troubleshooting Wireless Mouse Connectivity

Check:

* Battery level.
* Bluetooth adapter status.
* Pairing mode.
* Device pairing history.
* Wireless receiver connection.
* Interference from nearby wireless devices.

For Bluetooth diagnostics:

```bash
bluetoothctl devices
```

Inspect the Bluetooth service:

```bash
systemctl status bluetooth
```

# 🗁 Troubleshooting Mouse and Touchpad Problems

### 🖆 Mouse Not Detected

Check the physical connection:

1. Reconnect the USB mouse.
2. Try another USB port.
3. Replace the battery if wireless.
4. Test another mouse.
5. Inspect the input-device list.

Run:

```bash
sudo libinput list-devices
```

Inspect kernel input messages:

```bash
sudo dmesg | grep -iE 'input|mouse|hid'
```

### 🖆 Touchpad Not Working

Check:

1. Whether the touchpad is disabled in desktop settings.
2. Whether a laptop function key disables it.
3. Whether the touchpad is detected by the kernel.
4. Whether the required driver is available.
5. Whether the desktop environment recognizes the device.

Inspect input devices:

```bash
sudo libinput list-devices
```

Inspect the kernel input-device list:

```bash
cat /proc/bus/input/devices
```

### 🖆 Touchpad Gestures Not Working

Possible causes include:

* Hardware does not support the gesture.
* Gesture support is disabled.
* The active session has different gesture support.
* The desktop environment does not recognize the gesture.
* A third-party gesture tool conflicts with the desktop environment.

Check whether libinput recognizes the touchpad and its capabilities:

```bash
sudo libinput list-devices
```

### 🖆 Pointer Movement Is Too Fast or Too Slow

Adjust pointer speed through **Settings → Mouse & Touchpad**.

You can also inspect the configured speed:

```bash
gsettings get org.gnome.desktop.peripherals.mouse speed
```

For a touchpad:

```bash
gsettings get org.gnome.desktop.peripherals.touchpad speed
```

### 🖆 Touchpad Disables Automatically When Typing

Some systems use a feature that prevents accidental touchpad input while typing.

This behavior is commonly called *disable-while-typing*.

Inspect the setting:

```bash
gsettings get org.gnome.desktop.peripherals.touchpad disable-while-typing
```

Disable it:

```bash
gsettings set org.gnome.desktop.peripherals.touchpad disable-while-typing false
```

Enable it again:

```bash
gsettings set org.gnome.desktop.peripherals.touchpad disable-while-typing true
```

The setting is effective only when supported by the active input stack and device.

### 🖆 Right-Click Does Not Work

Check the configured click method.

Possible causes include:

* Incorrect mouse handedness.
* Touchpad click-method configuration.
* Hardware button problems.
* Application-specific mouse behavior.

Inspect the touchpad configuration:

```bash
gsettings list-recursively org.gnome.desktop.peripherals.touchpad
```

### 🖆 Wireless Mouse Disconnects Frequently

Check:

* Battery condition.
* Bluetooth signal strength.
* USB receiver placement.
* USB power-management behavior.
* Bluetooth service status.
* Device firmware and compatibility.

For Bluetooth devices:

```bash
bluetoothctl info AA:BB:CC:DD:EE:FF
```

Replace the address with the actual device address.

# 🗁 Practical Exercises

### 🖆 Exercise: Configure Mouse Speed

1. Open **Settings → Mouse & Touchpad**.
2. Adjust mouse speed.
3. Test pointer movement.
4. Inspect the setting through GSettings.

```bash
gsettings get org.gnome.desktop.peripherals.mouse speed
```

### 🖆 Exercise: Enable Touchpad Tap to Click

Enable tap to click:

```bash
gsettings set org.gnome.desktop.peripherals.touchpad tap-to-click true
```

Test single-finger and two-finger tapping.

### 🖆 Exercise: Configure Natural Scrolling

Enable natural scrolling for the touchpad:

```bash
gsettings set org.gnome.desktop.peripherals.touchpad natural-scroll true
```

Test scrolling in a browser or document viewer.

Restore the preferred setting afterward.

### 🖆 Exercise: Inspect Input Devices

Install the required tools:

```bash
sudo apt update
sudo apt install libinput-tools evtest
```

List devices:

```bash
sudo libinput list-devices
```

Monitor input events:

```bash
sudo libinput debug-events
```

Stop monitoring with `Ctrl + C`.

### 🖆 Exercise: Compare Mouse and Touchpad Configuration

Inspect both schemas:

```bash
gsettings list-recursively org.gnome.desktop.peripherals.mouse
```

```bash
gsettings list-recursively org.gnome.desktop.peripherals.touchpad
```

Identify settings shared by both devices and settings specific to the touchpad.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the difference between a mouse and a touchpad?
2. What does tap to click do?
3. What is natural scrolling?
4. What is libinput?
5. Which command lists input devices using libinput?
6. What is the purpose of `xinput`?
7. Why is `xinput` unsuitable for managing physical devices in a Wayland session?
8. What does disable-while-typing do?
9. Which GSettings schema stores GNOME touchpad preferences?
10. Why might touchpad gestures fail even when the touchpad works normally?

### 🖆 Answers

1. A mouse is an external pointing device, while a touchpad is a touch-sensitive pointing surface commonly integrated into laptops.
2. It allows users to click by tapping the touchpad.
3. It reverses the conventional scrolling direction to follow touchscreen-style movement.
4. It is a library that handles input-device events for Linux graphical environments.
5. `sudo libinput list-devices`.
6. It inspects and configures input devices in X11 sessions.
7. Wayland delegates physical input-device management to the compositor.
8. It prevents accidental touchpad input while typing.
9. `org.gnome.desktop.peripherals.touchpad`.
10. Gesture support depends on the hardware, driver, input stack, desktop environment, and session type.

# 🗁 Key Takeaways

* Linux supports a wide range of mouse and touchpad devices.
* GNOME provides graphical controls for pointer speed, handedness, tapping, and scrolling.
* GSettings allows mouse and touchpad preferences to be inspected and changed.
* libinput provides a common input-processing layer for Linux desktop environments.
* `xinput` is primarily intended for X11 sessions.
* Touchpad gestures depend on hardware and software support.
* Bluetooth mice can be managed through GNOME Settings or `bluetoothctl`.
* Input-device troubleshooting should begin by checking whether the kernel and libinput detect the hardware.

# 🗁 Further Reading

* [libinput Documentation](https://wayland.freedesktop.org/libinput/doc/latest/)
* [GNOME Help — Mouse and Touchpad](https://help.gnome.org/users/gnome-help/stable/mouse.html.en)
* [xinput Manual](https://www.x.org/releases/current/doc/man/man1/xinput.1.xhtml)
* [Linux Input Subsystem Documentation](https://docs.kernel.org/input/)
* [Bluetoothctl Manual](https://man.archlinux.org/man/bluetoothctl.1.en)
