# Sound and Audio Devices in Linux

Linux provides a flexible audio system that supports speakers, headphones, microphones, USB audio interfaces, Bluetooth headsets, HDMI audio, and professional recording equipment.

Modern Linux desktop environments generally use PipeWire or PulseAudio to manage audio devices and audio streams.

GNOME provides graphical controls for configuring:

* Output devices.
* Input devices.
* System volume.
* Application volume.
* Microphone levels.
* Audio profiles.
* Output ports.
* Sound effects.
* Audio routing.

Understanding the Linux audio stack helps you configure devices, troubleshoot sound problems, and manage audio from both graphical and command-line environments.

This guide focuses on Ubuntu and GNOME.

# 🗁 Understanding the Linux Audio Architecture

### 🖆 Overview of the Audio Stack

Linux audio processing involves multiple components.

```text
+----------------------------+
|       Applications         |
| Browser, VLC, Games, etc.  |
+----------------------------+
              |
              v
+----------------------------+
|     Audio Framework        |
|       PipeWire             |
|       or PulseAudio        |
+----------------------------+
              |
              v
+----------------------------+
|       Audio Services       |
| WirePlumber / Session Mgmt |
+----------------------------+
              |
              v
+----------------------------+
|       ALSA Library         |
|   Advanced Linux Sound     |
|      Architecture          |
+----------------------------+
              |
              v
+----------------------------+
|       Linux Kernel         |
|       Sound Drivers        |
+----------------------------+
              |
              v
+----------------------------+
|       Audio Hardware       |
| Speakers, Mic, Headphones  |
+----------------------------+
```

The exact architecture depends on the distribution and installed audio stack.

### 🖆 ALSA

ALSA stands for Advanced Linux Sound Architecture.

It provides the kernel-level sound subsystem and user-space library interfaces for audio hardware.

ALSA handles:

* Sound-card detection.
* Audio device drivers.
* Hardware playback.
* Audio capture.
* Mixer controls.
* Hardware-level audio configuration.

Useful ALSA commands include:

```bash
aplay -l
arecord -l
alsamixer
```

### 🖆 PulseAudio

PulseAudio is a sound server that manages audio streams and devices.

It provides:

* Application audio routing.
* Volume control.
* Audio-device selection.
* Per-application volume.
* Network audio capabilities.
* Audio format conversion.

Some Linux distributions still use PulseAudio directly.

Other distributions use PipeWire with PulseAudio compatibility.

### 🖆 PipeWire

PipeWire is a modern multimedia processing framework for Linux.

It supports:

* Audio playback.
* Audio recording.
* Low-latency audio.
* Video processing.
* Screen capture.
* Application audio routing.
* Professional audio workflows.

Many modern Ubuntu and GNOME installations use PipeWire.

### 🖆 WirePlumber

WirePlumber is a session and policy manager commonly used with PipeWire.

It manages:

* Audio-device selection.
* Device profiles.
* Audio routing.
* Application streams.
* Session policies.
* Device availability.

PipeWire provides the multimedia framework, while WirePlumber manages much of the session behavior.

# 🗁 Understanding Audio Devices

### 🖆 Audio Output Devices

Output devices play sound.

Common examples include:

* Built-in laptop speakers.
* External speakers.
* Wired headphones.
* USB headsets.
* Bluetooth headphones.
* HDMI monitor speakers.
* DisplayPort audio devices.

### 🖆 Audio Input Devices

Input devices capture sound.

Common examples include:

* Built-in laptop microphones.
* USB microphones.
* Headset microphones.
* Bluetooth headset microphones.
* Webcam microphones.
* Professional audio interfaces.

### 🖆 Audio Profiles

An audio profile defines how an audio device operates.

For example, a Bluetooth headset may provide:

* High-quality playback.
* Headset playback and microphone access.
* Different combinations of input and output capabilities.

The available profiles depend on the hardware, Bluetooth stack, and audio server.

### 🖆 Audio Ports

An audio device may expose multiple physical ports.

Examples include:

* Speakers.
* Headphones.
* Line Out.
* Microphone.
* HDMI output.

Selecting the correct port is important when a device is detected but no sound is produced.

# 🗁 Configuring Sound in GNOME

### 🖆 Opening Sound Settings

Open the sound configuration panel:

```bash
gnome-control-center sound
```

Alternatively:

1. Open **Settings**.
2. Navigate to **Sound**.

The Sound panel provides controls for output, input, volume, and sound behavior.

### 🖆 Selecting an Output Device

To select a speaker or headphone device:

1. Open **Settings → Sound**.
2. Locate the **Output** section.
3. Review the available output devices.
4. Select the required device.
5. Play audio to test it.

The desktop will route newly created audio streams to the selected output according to the audio-session policy.

### 🖆 Adjusting Output Volume

The output volume controls the playback level.

To adjust it:

1. Open **Settings → Sound**.
2. Locate the output volume slider.
3. Move the slider.
4. Test the sound.

Some devices also expose separate hardware volume controls.

### 🖆 Configuring Balance

Balance controls the relative output level between the left and right audio channels.

For example:

* Move left to emphasize the left channel.
* Move right to emphasize the right channel.
* Keep it centered for balanced output.

The balance control may not be available for every device.

### 🖆 Selecting an Input Device

To select a microphone:

1. Open **Settings → Sound**.
2. Locate the **Input** section.
3. Select the desired microphone.
4. Speak into it.
5. Observe the input-level indicator.

If the level indicator does not move, inspect the microphone connection, mute state, and device permissions.

### 🖆 Adjusting Microphone Volume

The input volume determines the level of captured audio.

A microphone level that is too low may make recordings difficult to hear.

A level that is too high may cause clipping and distortion.

Adjust the input slider while speaking at a normal volume.

### 🖆 Testing Microphone Input

Use GNOME's input-level indicator to confirm that the microphone receives sound.

You can also record a short test from the terminal using `arecord` when an ALSA capture device is available.

# 🗁 Managing Audio with PipeWire

### 🖆 Checking Whether PipeWire Is Installed

Run:

```bash
pipewire --version
```

Check the user service:

```bash
systemctl --user status pipewire
```

Check WirePlumber:

```bash
systemctl --user status wireplumber
```

Some installations may use a different session manager or service arrangement.

### 🖆 Checking PipeWire Processes

```bash
ps -ef | grep -E 'pipewire|wireplumber'
```

### 🖆 Listing Audio Devices and Nodes

Install the PipeWire utilities if necessary:

```bash
sudo apt update
sudo apt install pipewire-bin
```

List available audio objects:

```bash
wpctl status
```

The output commonly includes:

* Audio sinks.
* Audio sources.
* Playback streams.
* Recording streams.
* Device identifiers.

A sink represents an audio output destination.

A source represents an audio input source.

### 🖆 Inspecting the Default Audio Device

```bash
wpctl status
```

Look for the default markers in the audio device list.

### 🖆 Setting the Default Output Device

Identify the sink ID from:

```bash
wpctl status
```

Set the default sink:

```bash
wpctl set-default SINK_ID
```

Replace `SINK_ID` with the actual identifier.

For example:

```bash
wpctl set-default 52
```

The example ID is illustrative. Use the ID reported by your system.

### 🖆 Setting the Default Input Device

Identify the microphone source ID:

```bash
wpctl status
```

Set it as the default source:

```bash
wpctl set-default SOURCE_ID
```

Replace the placeholder with the actual source identifier.

### 🖆 Adjusting Output Volume

Increase the default output volume:

```bash
wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%+
```

Decrease it:

```bash
wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%-
```

Set a specific volume:

```bash
wpctl set-volume @DEFAULT_AUDIO_SINK@ 0.50
```

This sets the software volume to 50%.

### 🖆 Muting and Unmuting Output

Mute:

```bash
wpctl set-mute @DEFAULT_AUDIO_SINK@ 1
```

Unmute:

```bash
wpctl set-mute @DEFAULT_AUDIO_SINK@ 0
```

Toggle mute:

```bash
wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle
```

### 🖆 Adjusting Microphone Volume

Increase microphone volume:

```bash
wpctl set-volume @DEFAULT_AUDIO_SOURCE@ 5%+
```

Mute the microphone:

```bash
wpctl set-mute @DEFAULT_AUDIO_SOURCE@ 1
```

Unmute it:

```bash
wpctl set-mute @DEFAULT_AUDIO_SOURCE@ 0
```

Microphone volume should be adjusted carefully to avoid clipping.

# 🗁 Managing Audio with PulseAudio Compatibility

### 🖆 Understanding PulseAudio Compatibility

PipeWire can provide PulseAudio-compatible interfaces through `pipewire-pulse`.

This allows many existing PulseAudio applications and utilities to work without requiring the original PulseAudio server.

### 🖆 Checking PulseAudio Compatibility

Run:

```bash
pactl info
```

On a PipeWire system with PulseAudio compatibility, the server information may identify PipeWire.

### 🖆 Listing Output Devices

```bash
pactl list short sinks
```

### 🖆 Listing Input Devices

```bash
pactl list short sources
```

### 🖆 Listing Playback Streams

```bash
pactl list short sink-inputs
```

### 🖆 Listing Recording Streams

```bash
pactl list short source-outputs
```

### 🖆 Selecting a Default Output

```bash
pactl set-default-sink SINK_NAME
```

Replace `SINK_NAME` with a name returned by:

```bash
pactl list short sinks
```

### 🖆 Selecting a Default Input

```bash
pactl set-default-source SOURCE_NAME
```

### 🖆 Changing Output Volume

```bash
pactl set-sink-volume @DEFAULT_SINK@ 50%
```

### 🖆 Muting an Output

```bash
pactl set-sink-mute @DEFAULT_SINK@ 1
```

Unmute it:

```bash
pactl set-sink-mute @DEFAULT_SINK@ 0
```

### 🖆 Important Compatibility Note

`pactl` is a PulseAudio control utility.

It can work with PipeWire when the PulseAudio compatibility server is installed and active.

It is not guaranteed to work on every PipeWire installation.

# 🗁 Managing Audio with ALSA

### 🖆 Listing Playback Hardware

Use:

```bash
aplay -l
```

This lists ALSA playback hardware devices.

### 🖆 Listing Recording Hardware

```bash
arecord -l
```

This lists ALSA capture hardware devices.

### 🖆 Listing ALSA Configuration Devices

```bash
aplay -L
```

This displays available ALSA PCM device definitions.

### 🖆 Opening the ALSA Mixer

Run:

```bash
alsamixer
```

The terminal-based mixer provides controls for hardware mixer channels.

Useful keys include:

| Key | Action |
|---|---|
| Left / Right | Select a control |
| Up / Down | Increase or decrease volume |
| M | Toggle mute |
| Esc | Exit |

Press `F6` to select a sound card when multiple cards are available.

### 🖆 Saving ALSA Mixer Settings

Install the ALSA utilities if necessary:

```bash
sudo apt install alsa-utils
```

Save mixer settings:

```bash
sudo alsactl store
```

Restore saved settings:

```bash
sudo alsactl restore
```

These commands manage ALSA mixer state. They do not replace PipeWire or PulseAudio device routing.

# 🗁 Managing Application Audio

### 🖆 Per-Application Volume

Linux audio servers can manage volume independently for different applications.

For example:

* Browser: 30%.
* Music player: 70%.
* Video player: 50%.
* Communication application: 80%.

GNOME may expose application volume controls through its sound panel or volume indicator, depending on the version and active streams.

### 🖆 Using pavucontrol

`pavucontrol` is a graphical PulseAudio volume-control utility.

It also works with PipeWire systems that provide PulseAudio compatibility.

Install it:

```bash
sudo apt update
sudo apt install pavucontrol
```

Launch it:

```bash
pavucontrol
```

Useful tabs include:

| Tab | Purpose |
|---|---|
| Playback | Control application output streams |
| Recording | Control active recording streams |
| Output Devices | Configure output devices |
| Input Devices | Configure microphones |
| Configuration | Select available device profiles |

### 🖆 Changing an Application's Output Device

To route an application to a specific output:

1. Start audio playback in the application.
2. Open `pavucontrol`.
3. Navigate to **Playback**.
4. Locate the application stream.
5. Select the desired output device.

The audio stream can now use the selected device.

### 🖆 Understanding Audio Routing

Audio routing determines which device receives an application's audio.

For example:

```text
+------------------+
|   Web Browser    |
+------------------+
         |
         v
+------------------+
|   Audio Server   |
| PipeWire / PA    |
+------------------+
         |
         v
+------------------+
|   USB Headset    |
+------------------+
```

A browser can use a USB headset while another application uses built-in speakers, provided the audio server and desktop environment support the routing configuration.

# 🗁 Configuring Bluetooth Audio

### 🖆 Connecting a Bluetooth Headset

To connect a Bluetooth headset:

1. Enable Bluetooth.
2. Put the headset into pairing mode.
3. Open **Settings → Bluetooth**.
4. Select the headset.
5. Complete pairing.
6. Open **Settings → Sound**.
7. Select the headset as the output device.

If the headset includes a microphone, check whether the required input profile is available.

### 🖆 Understanding Bluetooth Audio Profiles

Bluetooth audio devices may support different profiles.

Common profiles include:

| Profile | Purpose |
|---|---|
| A2DP | High-quality stereo audio playback |
| HFP | Headset functionality with microphone support |
| HSP | Basic headset functionality |

A headset may switch from a high-quality playback profile to a communication profile when its microphone is used.

The resulting audio quality depends on the Bluetooth codec, profile, hardware, and software support.

### 🖆 Inspecting Bluetooth Audio Profiles

Open the GNOME Sound settings and inspect the available configuration for the connected headset.

You can also inspect Bluetooth device information:

```bash
bluetoothctl info AA:BB:CC:DD:EE:FF
```

Replace the address with the actual device address.

### 🖆 Troubleshooting Bluetooth Audio

If the headset connects but produces no sound:

* Confirm that the headset is selected as the output.
* Check the active audio profile.
* Verify that the headset is not muted.
* Disconnect and reconnect it.
* Inspect PipeWire device status.
* Check Bluetooth service status.

# 🗁 Configuring HDMI and DisplayPort Audio

### 🖆 Understanding HDMI Audio

HDMI and DisplayPort connections can carry both video and audio.

An external monitor or television may therefore appear as an audio output device.

### 🖆 Selecting HDMI Audio

1. Connect the external monitor.
2. Open **Settings → Sound**.
3. Locate the output-device list.
4. Select the HDMI or DisplayPort output.
5. Test audio playback.

The monitor must contain speakers or be connected to an audio system.

### 🖆 Inspecting HDMI Audio with ALSA

Run:

```bash
aplay -l
```

Look for audio hardware associated with the graphics device.

You can also inspect PipeWire devices:

```bash
wpctl status
```

### 🖆 HDMI Audio Not Available

Possible causes include:

* Incorrect monitor connection.
* Graphics-driver problems.
* Unsupported audio output.
* Monitor without built-in speakers.
* Incorrect audio profile.
* Display connection or hot-plug detection problems.

Inspect kernel messages:

```bash
sudo dmesg | grep -iE 'hdmi|audio|snd|hda'
```

# 🗁 Sound Effects and System Sounds

### 🖆 Understanding System Sounds

System sounds are audio notifications generated by the desktop environment.

Examples include:

* Notification sounds.
* Alert sounds.
* Login-related sounds.
* Error sounds.
* Interface feedback.

GNOME manages sound effects separately from ordinary application audio.

### 🖆 Configuring Sound Effects

Open **Settings → Sound** and inspect the available sound-effects controls.

Depending on the GNOME version, you may be able to:

* Enable or disable alert sounds.
* Change the alert sound.
* Adjust sound-effects volume.

### 🖆 Managing Sound Themes

Some desktop environments support sound themes.

A sound theme defines audio events associated with desktop notifications and interface actions.

Sound-theme availability and customization depend on the desktop environment and installed sound-theme packages.

# 🗁 Recording Audio in Linux

### 🖆 Understanding Audio Recording

Linux supports recording through ALSA, PipeWire, PulseAudio-compatible interfaces, and graphical applications.

Common recording use cases include:

* Voice recordings.
* Video conferencing.
* Screen recording.
* Podcast production.
* Audio editing.
* Software testing.

### 🖆 Recording with arecord

List available capture devices:

```bash
arecord -l
```

Record a short audio file using the default ALSA capture device:

```bash
arecord -d 10 -f cd test.wav
```

This records approximately ten seconds of audio in CD-quality format.

Play the recording:

```bash
aplay test.wav
```

### 🖆 Recording with a Graphical Application

You can use applications such as:

* GNOME Sound Recorder, where available.
* Audacity.
* OBS Studio.
* Ardour.

For example, install Audacity:

```bash
sudo apt update
sudo apt install audacity
```

Launch it:

```bash
audacity
```

Select the desired input device and configure the recording level.

# 🗁 Audio Troubleshooting

### 🖆 No Sound from Speakers

Check:

1. Whether the output device is correct.
2. Whether system volume is muted.
3. Whether application volume is muted.
4. Whether the selected output port is correct.
5. Whether the audio service is running.
6. Whether the hardware is detected.

Inspect PipeWire devices:

```bash
wpctl status
```

Inspect PulseAudio compatibility:

```bash
pactl info
```

Inspect ALSA playback hardware:

```bash
aplay -l
```

### 🖆 Microphone Not Working

Check:

* Whether the microphone is connected.
* Whether the correct input device is selected.
* Whether microphone volume is muted.
* Whether the application has microphone permission.
* Whether the active Bluetooth profile supports microphone input.

List available recording hardware:

```bash
arecord -l
```

Inspect PipeWire sources:

```bash
wpctl status
```

### 🖆 Audio Device Not Detected

Inspect hardware:

```bash
lspci -nnk | grep -A3 -i audio
```

Inspect USB audio devices:

```bash
lsusb
```

Inspect kernel messages:

```bash
sudo dmesg | grep -iE 'audio|sound|snd|hda'
```

Check ALSA playback hardware:

```bash
aplay -l
```

### 🖆 PipeWire Not Working

Inspect the user services:

```bash
systemctl --user status pipewire
systemctl --user status pipewire-pulse
systemctl --user status wireplumber
```

Restart the relevant services when appropriate:

```bash
systemctl --user restart pipewire pipewire-pulse wireplumber
```

The exact service names depend on the installed audio configuration.

### 🖆 Audio Crackling or Distortion

Possible causes include:

* Incorrect sample-rate configuration.
* Driver problems.
* High CPU load.
* Bluetooth connection problems.
* Audio-buffer underruns.
* Faulty cables or hardware.
* Excessive microphone gain.

Try:

1. Test another output device.
2. Reduce microphone or output gain.
3. Disconnect and reconnect external devices.
4. Inspect audio-service logs.
5. Check CPU usage during playback.
6. Test a different application.

### 🖆 Audio Works in One Application but Not Another

Possible causes include:

* Application-specific mute settings.
* Incorrect application output routing.
* Application audio-server compatibility.
* Device permissions.
* Application-specific audio configuration.

Open `pavucontrol` and inspect the application's playback stream.

### 🖆 Checking Audio Service Logs

For PipeWire:

```bash
journalctl --user -u pipewire -n 100 --no-pager
```

For WirePlumber:

```bash
journalctl --user -u wireplumber -n 100 --no-pager
```

For the PulseAudio compatibility service:

```bash
journalctl --user -u pipewire-pulse -n 100 --no-pager
```

These commands display recent service logs when the corresponding systemd user units exist.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify Audio Hardware

Run:

```bash
aplay -l
arecord -l
```

Identify:

* Playback devices.
* Recording devices.
* Built-in audio hardware.
* External USB audio devices.

### 🖆 Exercise: Configure Default Audio Output

Inspect available devices:

```bash
wpctl status
```

Identify an output sink and set it as the default:

```bash
wpctl set-default SINK_ID
```

Replace the placeholder with the actual sink identifier.

### 🖆 Exercise: Configure Microphone Volume

Inspect the audio sources:

```bash
wpctl status
```

Adjust the default microphone level:

```bash
wpctl set-volume @DEFAULT_AUDIO_SOURCE@ 5%+
```

Speak into the microphone and observe the input level in GNOME Settings.

### 🖆 Exercise: Route an Application to a Different Output

1. Connect two audio output devices.
2. Start playback in a browser.
3. Open `pavucontrol`.
4. Locate the browser stream.
5. Change its output device.
6. Confirm that audio is routed to the selected device.

### 🖆 Exercise: Record and Play Audio

Record ten seconds:

```bash
arecord -d 10 -f cd test.wav
```

Play the recording:

```bash
aplay test.wav
```

Inspect the generated file:

```bash
file test.wav
```

# 🗁 Knowledge Check

### 🖆 Questions

1. What is ALSA?
2. What is the difference between PipeWire and WirePlumber?
3. What is an audio sink?
4. What is an audio source?
5. What does `wpctl status` display?
6. Why does PipeWire provide PulseAudio compatibility?
7. What is the purpose of `pavucontrol`?
8. Which command lists ALSA playback devices?
9. Why can Bluetooth audio quality decrease when a headset microphone is active?
10. Which command records audio through ALSA?

### 🖆 Answers

1. ALSA is the Advanced Linux Sound Architecture, providing kernel-level audio support and user-space interfaces.
2. PipeWire provides the multimedia framework, while WirePlumber manages session policies and device routing.
3. An audio sink is an output destination such as speakers or headphones.
4. An audio source is an input device such as a microphone.
5. It displays PipeWire audio devices, streams, sinks, sources, and related identifiers.
6. It allows many existing PulseAudio applications and utilities to work with PipeWire.
7. It provides graphical controls for application streams, devices, volume, and audio routing.
8. `aplay -l`.
9. The headset may switch from a high-quality playback profile to a communication profile that supports microphone input.
10. `arecord`.

# 🗁 Key Takeaways

* Linux audio uses ALSA, an audio server or multimedia framework, and session-management components.
* PipeWire is a modern multimedia framework used by many current Linux distributions.
* WirePlumber manages PipeWire session policies and audio routing.
* GNOME provides graphical controls for input, output, volume, and device selection.
* `wpctl` manages PipeWire devices and audio streams.
* `pactl` provides PulseAudio-compatible control when the compatibility service is available.
* `alsamixer` manages ALSA mixer controls.
* `pavucontrol` provides detailed graphical audio routing and volume management.
* Bluetooth and HDMI audio require compatible hardware, drivers, and profiles.
* Troubleshooting should begin by identifying the audio hardware and checking the active audio services.

# 🗁 Further Reading

* [PipeWire Documentation](https://docs.pipewire.org/)
* [WirePlumber Documentation](https://pipewire.pages.freedesktop.org/wireplumber/)
* [ALSA Project](https://www.alsa-project.org/)
* [PulseAudio Documentation](https://www.freedesktop.org/wiki/Software/PulseAudio/)
* [GNOME Help — Sound](https://help.gnome.org/users/gnome-help/stable/sound.html.en)
* [Ubuntu Documentation](https://help.ubuntu.com/)
