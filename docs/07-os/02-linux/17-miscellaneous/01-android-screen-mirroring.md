# Android Screen Mirroring on Linux

Android screen mirroring allows you to display and control an Android device from a Linux desktop. It is useful for application testing, debugging, presentations, demonstrations, screen recording, and everyday device management.

One of the most popular tools for this purpose is **scrcpy** (Screen Copy). It mirrors an Android device over USB or TCP/IP without requiring root access or installing a permanent application on the Android device.

This guide covers installing scrcpy on Ubuntu, connecting Android devices, configuring wireless mirroring, controlling the device, recording the screen, and troubleshooting common problems.

# 🗁 What Is scrcpy?

scrcpy is an open-source application developed by Genymobile. It displays and controls Android devices connected to a computer.

Its main capabilities include:

* Displaying an Android screen in a desktop window.
* Controlling Android using a mouse and keyboard.
* Connecting through USB or TCP/IP.
* Recording Android screen activity.
* Adjusting resolution and bitrate.
* Copying and pasting text between devices.
* Transferring files through drag and drop.
* Forwarding audio on supported Android versions.
* Operating without root access.

Official project:

<https://github.com/Genymobile/scrcpy>

# 🗁 How Screen Mirroring Works

scrcpy uses Android Debug Bridge (ADB) to communicate with the Android device.

When connected, scrcpy starts a small server component on the device. The server captures screen frames and sends them to the Linux desktop, where the scrcpy client displays them.

```mermaid
flowchart TD
    A[Android Device] --> B[ADB Connection]
    B --> C[scrcpy Server]
    C --> D[Video and Audio Stream]
    D --> E[Linux scrcpy Client]
    E --> F[Desktop Window]
    F --> G[Mouse and Keyboard Input]
    G --> B
```

# 🗁 System Requirements

Before installing scrcpy, ensure that the following requirements are met:

* Ubuntu or another supported Linux distribution.
* A working USB connection or network connection.
* Android device with Developer Options enabled.
* USB debugging enabled for ADB connections.
* ADB and scrcpy installed on the Linux host.
* A compatible USB cable for wired connections.

For wireless connections, the Android device and Linux computer should normally be connected to the same local network.

# 🗁 Install ADB

ADB is the communication tool used to connect Linux to Android devices.

Update the package index:

```bash
sudo apt update
```

Install ADB:

```bash
sudo apt install adb -y
```

Verify the installation:

```bash
adb version
```

Check the ADB server:

```bash
adb start-server
```

# 🗁 Install scrcpy

On Ubuntu, install scrcpy through APT:

```bash
sudo apt install scrcpy -y
```

Verify the installed version:

```bash
scrcpy --version
```

Check the available command-line options:

```bash
scrcpy --help
```

The Ubuntu repository version may be older than the latest upstream release. If you need newer features or compatibility fixes, follow the official installation instructions:

<https://github.com/Genymobile/scrcpy/blob/master/doc/linux.md>

Avoid mixing incompatible scrcpy client and server versions.

# 🗁 Enable Android Developer Options

USB debugging must be enabled before ADB can communicate with the Android device.

The exact menu names vary between Android manufacturers.

Typical steps:

1. Open Android Settings.
2. Navigate to About phone.
3. Locate Build number.
4. Tap Build number seven times.
5. Enter the device PIN or password if requested.
6. Return to Settings.
7. Open Developer options.
8. Enable USB debugging.

On some devices, Developer options may appear under:

* Settings → System → Developer options.
* Settings → Additional settings → Developer options.
* Settings → About phone → Software information.

# 🗁 Connect Android Through USB

Connect the Android device to the Linux computer using a USB cable.

Check whether ADB detects the device:

```bash
adb devices
```

A successful connection may look like this:

```text
List of devices attached
ABC123456789    device
```

If Android displays an authorization prompt, unlock the device and approve the computer's RSA debugging key.

Then run:

```bash
adb devices
```

The device should now appear with the status `device`.

# 🗁 Understand ADB Device States

ADB may report several connection states.

| State | Meaning |
|---|---|
| `device` | Device is connected and authorized |
| `unauthorized` | Device authorization has not been approved |
| `offline` | Device is detected but not responding correctly |
| No device listed | ADB cannot detect the device |

If the device is unauthorized, unlock Android and approve the debugging prompt.

If the device is offline, reconnect the cable and restart the ADB server:

```bash
adb kill-server
adb start-server
adb devices
```

# 🗁 Start Screen Mirroring

Once ADB detects the Android device, start scrcpy:

```bash
scrcpy
```

A window should appear showing the Android screen.

You can interact with the device using:

* Mouse clicks for touch input.
* Mouse movement for pointer interaction.
* Keyboard input for text.
* Keyboard shortcuts for common actions.

To close the mirroring window, press `Ctrl+C` in the terminal or close the window.

# 🗁 Select a Specific Android Device

When multiple Android devices or emulators are connected, list them:

```bash
adb devices
```

Example:

```text
List of devices attached
ABC123456789    device
XYZ987654321    device
```

Connect to a specific device using its serial number:

```bash
scrcpy -s ABC123456789
```

You can also specify the serial using the long option:

```bash
scrcpy --serial ABC123456789
```

# 🗁 Wireless Screen Mirroring

scrcpy supports wireless mirroring through ADB over TCP/IP.

There are two common approaches:

* Traditional ADB TCP/IP mode, usually initiated through USB.
* Android Wireless debugging, which uses Android's pairing mechanism on supported devices.

The Wireless debugging approach is generally preferable when the Android version and scrcpy/ADB setup support it.

# 🗁 Enable Wireless Debugging

On Android 11 and later, many devices support Wireless debugging.

Typical steps:

1. Connect the Android device and Linux computer to the same network.
2. Open Android Settings.
3. Navigate to Developer options.
4. Enable Wireless debugging.
5. Open the Wireless debugging settings.
6. Select Pair device with pairing code.
7. Note the displayed IP address, pairing port, and pairing code.

The pairing port and connection port may be different.

# 🗁 Pair Android with ADB

Use the IP address and pairing port displayed on the Android device:

```bash
adb pair 192.168.1.100:37123
```

Enter the pairing code when prompted.

Example:

```text
Enter pairing code: 123456
Successfully paired to 192.168.1.100:37123
```

The address and port above are examples. Use the values displayed on your own device.

# 🗁 Connect Through Wireless ADB

After pairing, use the connection address shown in the Wireless debugging screen.

```bash
adb connect 192.168.1.100:42117
```

Verify the connection:

```bash
adb devices
```

Start scrcpy:

```bash
scrcpy
```

When only one authorized device is available, scrcpy normally selects it automatically.

If multiple devices are connected, specify the appropriate serial.

# 🗁 Traditional ADB TCP/IP Mode

Another method is to enable TCP/IP debugging through an existing USB connection.

Connect the device through USB and verify:

```bash
adb devices
```

Switch ADB to TCP/IP mode:

```bash
adb tcpip 5555
```

Find the Android device IP address through its Wi-Fi network settings.

You can also inspect network interfaces through ADB:

```bash
adb shell ip addr
```

Connect using the device IP address:

```bash
adb connect 192.168.1.100:5555
```

Start scrcpy:

```bash
scrcpy
```

The IP address is an example. Replace it with the actual address assigned to your Android device.

To return to a normal USB debugging connection, disconnect the wireless connection and reconnect using USB as appropriate.

```bash
adb disconnect 192.168.1.100:5555
```

# 🗁 Control Android Using Keyboard and Mouse

scrcpy supports mouse and keyboard interaction.

Common operations include:

| Action | Operation |
|---|---|
| Touch | Left mouse click |
| Scroll | Mouse wheel |
| Back | Right-click or configured shortcut |
| Home | Home shortcut |
| App switcher | Recent-apps shortcut |
| Text input | Type using the keyboard |
| Drag and drop | Drag supported files into the window |

Keyboard shortcuts may vary by scrcpy version and platform.

Display the shortcut reference:

```bash
scrcpy --help
```

# 🗁 Adjust Mirroring Resolution

For better performance, limit the maximum video dimensions:

```bash
scrcpy --max-size=1280
```

This limits the longer video dimension to approximately 1280 pixels while preserving the aspect ratio.

For a higher-resolution display:

```bash
scrcpy --max-size=1920
```

The actual result depends on the Android display resolution and scrcpy version.

Reducing the maximum size can improve responsiveness on slower computers or wireless networks.

# 🗁 Adjust Video Bitrate

The video bitrate affects image quality and network bandwidth.

Example with a 4 Mbps bitrate:

```bash
scrcpy --video-bit-rate=4M
```

Use a higher bitrate for better image quality:

```bash
scrcpy --video-bit-rate=8M
```

Use a lower bitrate when network bandwidth is limited:

```bash
scrcpy --video-bit-rate=2M
```

Higher bitrates generally improve visual quality but require more bandwidth.

# 🗁 Adjust Frame Rate

Limit the maximum frame rate:

```bash
scrcpy --max-fps=30
```

For smoother motion on supported devices:

```bash
scrcpy --max-fps=60
```

The actual frame rate depends on the Android device, encoder, host computer, and connection.

# 🗁 Turn Off the Android Display

You can mirror the Android screen while turning off the physical device display:

```bash
scrcpy --turn-screen-off
```

This is useful when controlling the phone from a desktop and reducing power consumption from the physical display.

To turn the display back on, use the device's power button or an appropriate scrcpy control.

# 🗁 Keep the Android Screen Awake

Prevent the Android device from sleeping while scrcpy is running:

```bash
scrcpy --stay-awake
```

This is useful during long testing sessions, presentations, and demonstrations.

# 🗁 Mirror Without Displaying the Android Screen

scrcpy supports headless operation for workflows that do not require a visible video window.

For example:

```bash
scrcpy --no-video --no-audio
```

This mode does not provide a visible screen mirror. It is useful only for supported control or device-management workflows, not ordinary screen viewing.

# 🗁 Record Android Screen

scrcpy can record the mirrored screen directly to a video file.

Record the screen:

```bash
scrcpy --record=recording.mp4
```

Record with a specific resolution limit:

```bash
scrcpy \
    --max-size=1280 \
    --record=recording.mp4
```

Record at a limited frame rate:

```bash
scrcpy \
    --max-fps=30 \
    --record=recording.mp4
```

The output file is saved in the current working directory unless another path is specified.

# 🗁 Capture Screenshots

Use ADB to capture a screenshot:

```bash
adb shell screencap -p /sdcard/screenshot.png
```

Pull the screenshot to Linux:

```bash
adb pull /sdcard/screenshot.png .
```

Alternatively, use the screenshot shortcut provided by your installed scrcpy version.

# 🗁 Copy and Paste Text

scrcpy supports clipboard synchronization between Android and the Linux desktop.

You can copy text from Linux and paste it into Android applications.

You can also copy supported text from Android and paste it into Linux applications.

Clipboard behavior depends on the Android version, scrcpy version, and application permissions.

# 🗁 Transfer Files

Drag and drop supported files into the scrcpy window to transfer them to the Android device.

You can also use ADB directly.

Push a file:

```bash
adb push document.pdf /sdcard/Download/
```

Pull a file:

```bash
adb pull /sdcard/Download/document.pdf .
```

List downloaded files:

```bash
adb shell ls /sdcard/Download/
```

# 🗁 Audio Forwarding

Recent scrcpy versions support audio forwarding on compatible Android devices.

Start mirroring with audio:

```bash
scrcpy --audio
```

Disable audio forwarding:

```bash
scrcpy --no-audio
```

Audio support depends on the Android version and device capabilities. Some applications may restrict audio capture.

Check the installed version's supported options:

```bash
scrcpy --help
```

# 🗁 Useful scrcpy Commands

| Task | Command |
|---|---|
| Start mirroring | `scrcpy` |
| Select device | `scrcpy -s SERIAL` |
| Limit resolution | `scrcpy --max-size=1280` |
| Set bitrate | `scrcpy --video-bit-rate=4M` |
| Limit FPS | `scrcpy --max-fps=30` |
| Turn off device display | `scrcpy --turn-screen-off` |
| Keep device awake | `scrcpy --stay-awake` |
| Record screen | `scrcpy --record=recording.mp4` |
| Mirror with audio | `scrcpy --audio` |
| Show help | `scrcpy --help` |

# 🗁 Troubleshooting

**ADB does not detect the Android device**

Check the USB cable and connection.

Restart ADB:

```bash
adb kill-server
adb start-server
adb devices
```

Try another USB port or cable.

Check whether the Android device is configured for file transfer or another suitable USB mode.

**Device shows unauthorized**

Unlock Android and approve the USB debugging authorization prompt.

If necessary, revoke USB debugging authorizations in Developer options and reconnect the device.

**scrcpy command is not found**

Install scrcpy:

```bash
sudo apt update
sudo apt install scrcpy -y
```

Check the executable:

```bash
command -v scrcpy
```

**Wireless connection fails**

Check the Android and Linux IP addresses:

```bash
ip address
```

Verify that both devices can communicate over the local network.

Check the connection:

```bash
adb devices
```

Reconnect using the correct IP address and port.

Some Wi-Fi networks use client isolation, which prevents connected devices from communicating with one another.

**Mirroring is slow**

Reduce the video resolution:

```bash
scrcpy --max-size=1024
```

Reduce the bitrate:

```bash
scrcpy --video-bit-rate=2M
```

Limit the frame rate:

```bash
scrcpy --max-fps=30
```

For wireless mirroring, use a stable Wi-Fi connection or switch to USB.

**Black screen appears**

Check whether the Android device is locked or displaying protected content.

Some applications prevent screen capture for security or copyright reasons. Such content may appear black even when ordinary Android applications mirror correctly.

**Audio is not working**

Verify that the installed scrcpy version supports audio forwarding.

Check the Android version and audio capture permissions.

Run:

```bash
scrcpy --help
```

**Multiple devices are connected**

List connected devices:

```bash
adb devices
```

Specify the intended device:

```bash
scrcpy -s SERIAL
```

Replace `SERIAL` with the actual device identifier.

# 🗁 Security Considerations

ADB provides powerful debugging and device-management access.

Follow these practices:

* Enable USB debugging only when needed.
* Approve debugging access only for trusted computers.
* Avoid exposing ADB TCP/IP ports to untrusted networks.
* Use Wireless debugging pairing instead of leaving an unauthenticated debugging connection enabled.
* Disconnect wireless ADB sessions when finished.
* Disable Developer options or USB debugging when they are no longer needed.
* Avoid connecting Android devices to untrusted computers.
* Do not use screen mirroring to access another person's device without permission.

Disconnect a wireless ADB connection:

```bash
adb disconnect
```

Stop the ADB server:

```bash
adb kill-server
```

# 🗁 Practical Labs

**Lab: USB screen mirroring**

1. Install ADB and scrcpy.
2. Enable Developer options on Android.
3. Enable USB debugging.
4. Connect the Android device to Linux.
5. Authorize the computer.
6. Run `adb devices`.
7. Launch scrcpy.
8. Control Android using the mouse and keyboard.

**Lab: Wireless screen mirroring**

1. Connect the Android device and Linux computer to the same network.
2. Enable Wireless debugging.
3. Pair using `adb pair`.
4. Connect using `adb connect`.
5. Verify the connection.
6. Start scrcpy.
7. Disconnect the wireless session when finished.

**Lab: Optimize mirroring performance**

1. Start scrcpy using its default settings.
2. Set the maximum resolution to 1280.
3. Reduce the video bitrate.
4. Limit the frame rate to 30 FPS.
5. Compare responsiveness and image quality.
6. Record the best configuration for your device.

**Lab: Record an Android demonstration**

1. Connect an Android device.
2. Start scrcpy with recording enabled.
3. Open an application.
4. Perform a short demonstration.
5. Stop the recording.
6. Play the resulting MP4 file.
7. Verify the video and audio, if audio was enabled.

# 🗁 Knowledge Check

1. What is scrcpy?
2. What role does ADB play in screen mirroring?
3. Why must USB debugging be enabled?
4. What does the `adb devices` command display?
5. How do you pair an Android device using Wireless debugging?
6. What is the difference between ADB pairing and ADB connection?
7. Which option limits the maximum mirroring resolution?
8. How can you record an Android screen using scrcpy?
9. How can you transfer files between Linux and Android?
10. Why should wireless ADB connections be disconnected when they are no longer needed?

# 🗁 Key Takeaways

* scrcpy provides Android screen mirroring and control from Linux.
* ADB handles communication between the Linux host and Android device.
* USB and wireless connections are both supported.
* Wireless debugging provides a convenient pairing-based connection method on supported Android devices.
* Resolution, bitrate, and frame rate can be adjusted to improve performance.
* Screen recording, clipboard synchronization, and file transfer make scrcpy useful for development and daily workflows.
* ADB debugging access should be limited to trusted computers and networks.

# 🗁 Further Reading

* [scrcpy Official GitHub Repository](https://github.com/Genymobile/scrcpy)
* [scrcpy Linux Installation](https://github.com/Genymobile/scrcpy/blob/master/doc/linux.md)
* [scrcpy Documentation](https://github.com/Genymobile/scrcpy/tree/master/doc)
* [Android Debug Bridge Documentation](https://developer.android.com/tools/adb)
* [Android Developer Options](https://developer.android.com/studio/debug/dev-options)
