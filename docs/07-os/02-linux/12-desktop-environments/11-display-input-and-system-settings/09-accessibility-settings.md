# Accessibility Settings in Linux

Accessibility features make operating systems easier to use for people with different physical, sensory, cognitive, and interaction needs.

Linux desktop environments provide accessibility tools that improve usability through alternative input methods, visual adjustments, screen reading, magnification, and assistive technologies.

GNOME includes several built-in accessibility features, such as:

* Screen reader.
* Screen magnifier.
* Large text.
* High contrast.
* Color filters.
* Sticky Keys.
* Slow Keys.
* Bounce Keys.
* Mouse Keys.
* On-screen keyboard.
* Visual alerts.
* Accessibility shortcuts.

These features help users interact with the desktop according to their individual requirements.

This guide focuses on Ubuntu and GNOME.

# 🗁 Understanding Linux Accessibility

### 🖆 What Is Accessibility?

Accessibility is the practice of designing software and interfaces so people with different abilities can use them effectively.

Operating-system accessibility includes:

* Visual accessibility.
* Hearing accessibility.
* Motor accessibility.
* Cognitive accessibility.
* Alternative input methods.
* Assistive technologies.

### 🖆 Accessibility Architecture

Linux accessibility involves multiple components.

```text
+--------------------------------+
|        User Applications       |
| Browser, Office, Terminal      |
+--------------------------------+
                |
                v
+--------------------------------+
|       Desktop Environment      |
|             GNOME              |
+--------------------------------+
                |
                v
+--------------------------------+
|      Accessibility Services    |
| Orca / AT-SPI / Assistive Tools|
+--------------------------------+
                |
                v
+--------------------------------+
|       Input and Display        |
| Keyboard / Mouse / Monitor     |
+--------------------------------+
```

Important accessibility components include:

| Component | Purpose |
|---|---|
| GNOME Accessibility | Desktop accessibility settings |
| Orca | Screen reader |
| AT-SPI | Assistive Technology Service Provider Interface |
| GNOME Magnifier | Screen magnification |
| On-screen Keyboard | Alternative text input |
| Accessibility Toolkit | Application accessibility support |

# 🗁 Opening Accessibility Settings

### 🖆 Using GNOME Settings

Open the accessibility panel:

```bash
gnome-control-center accessibility
```

Alternatively:

1. Open **Settings**.
2. Select **Accessibility**.

GNOME organizes accessibility options into categories such as:

* Seeing.
* Hearing.
* Typing.
* Pointing and Clicking.

The exact categories and available options depend on the GNOME version.

### 🖆 Understanding the Accessibility Overview

The accessibility panel provides controls for:

* Screen reader.
* Screen magnification.
* Text size.
* Contrast.
* Color filters.
* Visual alerts.
* Keyboard accessibility.
* Pointer accessibility.
* On-screen keyboard.

Some features can also be enabled through keyboard shortcuts.

# 🗁 Visual Accessibility

### 🖆 Large Text

Large Text increases the size of text displayed throughout supported GNOME interface elements.

This helps users who have difficulty reading small text.

Enable large text:

```bash
gsettings set org.gnome.desktop.interface text-scaling-factor 1.25
```

Increase the scaling factor further:

```bash
gsettings set org.gnome.desktop.interface text-scaling-factor 1.5
```

Restore the default scaling factor:

```bash
gsettings reset org.gnome.desktop.interface text-scaling-factor
```

Inspect the current value:

```bash
gsettings get org.gnome.desktop.interface text-scaling-factor
```

The scaling factor affects supported interface text, but individual applications may handle scaling differently.

### 🖆 Screen Magnifier

A screen magnifier enlarges part of the desktop or the entire screen.

It helps users who have difficulty seeing small interface elements.

GNOME provides built-in magnification functionality.

Enable magnification:

```bash
gsettings set org.gnome.desktop.a11y.applications screen-magnifier-enabled true
```

Disable magnification:

```bash
gsettings set org.gnome.desktop.a11y.applications screen-magnifier-enabled false
```

Inspect the current value:

```bash
gsettings get org.gnome.desktop.a11y.applications screen-magnifier-enabled
```

The magnifier can also be configured through GNOME Accessibility settings.

### 🖆 High Contrast

High Contrast improves the distinction between interface elements.

It can make text, buttons, borders, and other controls easier to identify.

Open:

**Settings → Accessibility → Seeing**

Enable the available high-contrast option.

High-contrast behavior depends on the selected GTK theme and application support.

### 🖆 Color Filters

Color filters adjust displayed colors to improve visibility for users with certain color-vision requirements.

Depending on the desktop version, available options may include:

* Grayscale.
* Color adjustment.
* Color-vision filters.

Open:

**Settings → Accessibility → Seeing**

Select the appropriate color-filter option when available.

Color filters may affect the entire desktop or only supported display components.

### 🖆 Cursor Size

A larger pointer makes the mouse cursor easier to locate.

Inspect available cursor settings:

```bash
gsettings list-recursively org.gnome.desktop.interface | grep cursor
```

Set the cursor size:

```bash
gsettings set org.gnome.desktop.interface cursor-size 32
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.interface cursor-size
```

Available cursor sizes depend on the installed cursor theme.

### 🖆 Display Scaling

Display scaling increases the size of interface elements across the desktop.

It is useful on high-resolution monitors where default interface elements may appear too small.

Open:

**Settings → Displays**

Select an appropriate scaling value.

Display scaling and text scaling are related but different:

| Feature | Purpose |
|---|---|
| Text Scaling | Changes interface text size |
| Display Scaling | Changes the size of interface elements |
| Magnification | Enlarges a region of the screen |

# 🗁 Screen Reader and Orca

### 🖆 Understanding Screen Readers

A screen reader converts interface information into spoken output or, when supported, Braille output.

Screen readers help users who cannot rely on visual interaction.

They can communicate:

* Text content.
* Window titles.
* Buttons.
* Menus.
* Form labels.
* Keyboard focus.
* Application notifications.
* Navigation structure.

### 🖆 Understanding Orca

Orca is a free and open-source screen reader for Linux.

It works with accessible desktop applications through accessibility interfaces such as AT-SPI.

Orca supports:

* Speech output.
* Braille displays.
* Keyboard navigation.
* Application interaction.
* Screen-reader preferences.

### 🖆 Installing Orca

Install Orca:

```bash
sudo apt update
sudo apt install orca
```

Launch it:

```bash
orca
```

### 🖆 Enabling the Screen Reader

Open:

**Settings → Accessibility → Seeing → Screen Reader**

Enable the screen reader.

You can also use the screen-reader shortcut when supported by the GNOME version and configuration.

### 🖆 Configuring Orca Preferences

Open Orca preferences using:

```bash
orca --setup
```

Available settings may include:

* Speech output.
* Voice configuration.
* Speech rate.
* Pitch.
* Verbosity.
* Keyboard behavior.
* Braille configuration.

The exact options depend on the installed Orca version and available speech or Braille components.

### 🖆 Understanding AT-SPI

AT-SPI stands for Assistive Technology Service Provider Interface.

It provides accessibility information and interaction interfaces between applications and assistive technologies.

For example:

```text
+----------------------+
|   GNOME Application  |
+----------------------+
           |
           v
+----------------------+
|        AT-SPI        |
+----------------------+
           |
           v
+----------------------+
|         Orca         |
+----------------------+
           |
           v
+----------------------+
|   Speech / Braille   |
+----------------------+
```

Applications need to expose accessible information for screen readers to interact with their interface effectively.

# 🗁 Keyboard Accessibility

### 🖆 Understanding Keyboard Accessibility

Keyboard accessibility allows users to interact with the desktop without relying entirely on a mouse.

GNOME supports several keyboard-related accessibility features.

These include:

* Sticky Keys.
* Slow Keys.
* Bounce Keys.
* Toggle Keys.
* On-screen Keyboard.

Open:

**Settings → Accessibility → Typing**

### 🖆 Sticky Keys

Sticky Keys allows modifier keys to remain logically active after being pressed.

Modifier keys include:

* Shift.
* Ctrl.
* Alt.
* Super.

Without Sticky Keys, a shortcut such as `Ctrl + C` normally requires pressing both keys simultaneously.

With Sticky Keys, a user can press Ctrl first and then C.

This helps users who have difficulty pressing multiple keys simultaneously.

Enable Sticky Keys through GNOME Accessibility settings.

### 🖆 Slow Keys

Slow Keys introduces a delay before a keyboard keypress is accepted.

It helps users who may accidentally press keys.

A key must be held for a configured period before the system registers it.

Enable Slow Keys through:

**Settings → Accessibility → Typing**

### 🖆 Bounce Keys

Bounce Keys ignores repeated keypresses that occur within a configured time interval.

It is useful for users who experience involuntary repeated keypresses.

Enable Bounce Keys through the Typing accessibility settings.

### 🖆 Toggle Keys

Toggle Keys provides an indication when certain locking keys change their state.

Examples include:

* Caps Lock.
* Num Lock.
* Scroll Lock.

Depending on the desktop version, this feature may be available through accessibility settings or additional configuration.

### 🖆 On-screen Keyboard

An on-screen keyboard displays a virtual keyboard on the desktop.

Users can enter text by selecting keys with a mouse, touchscreen, or another supported pointing device.

Enable it through:

**Settings → Accessibility → Typing → Screen Keyboard**

Availability and activation behavior may vary across GNOME versions.

### 🖆 Keyboard Navigation

Keyboard navigation allows users to move between interface elements without using a mouse.

Common navigation keys include:

| Key | Typical Function |
|---|---|
| Tab | Move to the next focusable element |
| Shift + Tab | Move to the previous focusable element |
| Enter | Activate a selected control |
| Space | Toggle or activate a control |
| Arrow Keys | Navigate menus and lists |
| Esc | Close menus or dialogs |

Individual applications may define additional keyboard behavior.

# 🗁 Mouse and Pointing Accessibility

### 🖆 Understanding Pointing Accessibility

Pointing accessibility improves interaction with the desktop for users who have difficulty using a conventional mouse.

GNOME provides features such as:

* Mouse Keys.
* Click Assist.
* Hover Click.
* Pointer size.
* Pointer speed.

Open:

**Settings → Accessibility → Pointing and Clicking**

### 🖆 Mouse Keys

Mouse Keys allows users to control the pointer using the numeric keypad.

This is useful when a physical mouse is difficult to operate.

Enable Mouse Keys through the accessibility settings.

The numeric keypad can then be used to move the pointer and perform supported clicking actions.

The exact key mappings depend on the desktop implementation and configuration.

### 🖆 Click Assist

Click Assist provides alternative methods of generating mouse clicks.

It can help users who cannot comfortably press mouse buttons.

Depending on the available configuration, supported methods may include:

* Secondary click through a long press.
* Simulated clicking.
* Click-and-hold assistance.

### 🖆 Hover Click

Hover Click allows a mouse click to occur after the pointer remains stationary over an interface element for a configured duration.

It can help users who can move a pointer but have difficulty physically pressing mouse buttons.

Enable it through:

**Settings → Accessibility → Pointing and Clicking**

### 🖆 Pointer Speed

Pointer speed controls how quickly the pointer moves in response to physical mouse movement.

Open:

**Settings → Mouse & Touchpad**

Adjust the pointer-speed slider.

A lower speed may improve precision, while a higher speed may reduce the physical movement required.

### 🖆 Enlarging the Pointer

Set a larger cursor:

```bash
gsettings set org.gnome.desktop.interface cursor-size 48
```

Restore the default value:

```bash
gsettings reset org.gnome.desktop.interface cursor-size
```

# 🗁 Hearing Accessibility

### 🖆 Understanding Hearing Accessibility

Hearing accessibility provides alternative ways to communicate information normally presented through sound.

Examples include:

* Visual alerts.
* Notification banners.
* On-screen notifications.
* Keyboard feedback.
* Captions in supported applications.

### 🖆 Visual Alerts

Visual alerts provide visual feedback when a system sound or alert occurs.

This can help users who cannot hear audio notifications.

Open:

**Settings → Accessibility → Hearing**

Enable the available visual-alert feature.

Depending on the GNOME version, visual alerts may include screen flashing or other visual feedback.

### 🖆 Configuring System Notifications

GNOME notifications provide visual information about application events.

Open:

**Settings → Notifications**

Configure:

* Application notifications.
* Notification banners.
* Lock-screen notifications.
* Do Not Disturb behavior.

### 🖆 Understanding Captions

Captions display spoken content as text.

They are particularly useful for video playback, meetings, and multimedia applications.

Caption availability depends on the application and media source.

Examples include:

* Video-player subtitles.
* Meeting captions.
* Browser-supported captions.
* Live transcription tools.

### 🖆 Using Live Captions

Live captioning tools convert audio into text in real time.

Linux applications and desktop integrations may provide this functionality through speech-recognition services.

Support, language availability, and processing requirements depend on the selected application.

# 🗁 Cognitive and Interaction Accessibility

### 🖆 Understanding Cognitive Accessibility

Cognitive accessibility focuses on making software easier to understand and operate.

Helpful interface characteristics include:

* Consistent navigation.
* Clear labels.
* Predictable behavior.
* Reduced visual complexity.
* Readable typography.
* Clear notifications.
* Simple workflows.

### 🖆 Reducing Interface Animations

Reducing unnecessary animations can make the interface less visually distracting.

Inspect GNOME animation settings:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

Disable animations:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

Enable them again:

```bash
gsettings set org.gnome.desktop.interface enable-animations true
```

### 🖆 Improving Text Readability

Text readability can be improved by:

* Increasing text size.
* Selecting readable fonts.
* Using sufficient contrast.
* Adjusting display scaling.
* Avoiding overly decorative typefaces.

GNOME allows font configuration through supported appearance tools and settings.

### 🖆 Managing Notifications

Too many notifications can interrupt concentration.

GNOME allows users to control notification behavior.

Open:

**Settings → Notifications**

You can configure individual applications and use Do Not Disturb mode where available.

# 🗁 Configuring Accessibility with gsettings

### 🖆 Understanding gsettings

`gsettings` is a command-line tool for reading and changing settings stored through the GSettings system.

It can be used to configure supported GNOME accessibility options.

### 🖆 Listing Accessibility Schemas

Search for accessibility-related schemas:

```bash
gsettings list-schemas | grep -i a11y
```

Inspect a schema's keys:

```bash
gsettings list-keys org.gnome.desktop.a11y.applications
```

### 🖆 Inspecting Accessibility Settings

Read available application accessibility settings:

```bash
gsettings list-recursively org.gnome.desktop.a11y.applications
```

Inspect interface settings:

```bash
gsettings list-recursively org.gnome.desktop.interface
```

Inspect keyboard accessibility settings:

```bash
gsettings list-recursively org.gnome.desktop.a11y.keyboard
```

Some schemas may not be installed or available in every desktop configuration.

### 🖆 Resetting an Accessibility Setting

Reset a specific setting to its default:

```bash
gsettings reset org.gnome.desktop.interface text-scaling-factor
```

Reset the cursor size:

```bash
gsettings reset org.gnome.desktop.interface cursor-size
```

Resetting an individual key is generally preferable to resetting an entire schema.

# 🗁 Assistive Technology Tools

### 🖆 Orca Screen Reader

Orca provides spoken and Braille access to supported applications.

Install:

```bash
sudo apt install orca
```

Launch:

```bash
orca
```

### 🖆 Speech Dispatcher

Speech Dispatcher is a common speech-output service used by Linux assistive technologies.

It provides a standardized interface for speech synthesis.

Install it when required:

```bash
sudo apt install speech-dispatcher
```

Inspect its status:

```bash
systemctl --user status speech-dispatcher
```

The service may be started on demand rather than running continuously.

### 🖆 eSpeak NG

eSpeak NG is a compact speech-synthesis engine.

Install:

```bash
sudo apt install espeak-ng
```

Convert text to speech:

```bash
espeak-ng "Linux accessibility provides alternative ways to interact with a computer."
```

List available voices:

```bash
espeak-ng --voices
```

### 🖆 Onboard

Onboard is an alternative on-screen keyboard application.

Install:

```bash
sudo apt update
sudo apt install onboard
```

Launch:

```bash
onboard
```

Onboard provides a virtual keyboard that can be used with supported pointing devices.

### 🖆 Magnification Tools

GNOME includes built-in magnification support.

Additional Linux desktop tools may provide more specialized magnification or visual assistance.

Choose a tool based on:

* Magnification quality.
* Keyboard controls.
* Screen-reader compatibility.
* Desktop integration.
* Display-server support.

# 🗁 Accessibility in Applications

### 🖆 Understanding Application Accessibility

Desktop accessibility depends not only on GNOME but also on the applications being used.

Applications should expose meaningful accessibility information.

For example:

* Buttons should have accessible names.
* Images should have appropriate text alternatives.
* Form controls should have labels.
* Keyboard focus should be visible.
* Dialogs should expose their structure.
* Interactive elements should support keyboard navigation.

### 🖆 GTK Accessibility

GTK applications use accessibility interfaces to expose application information to assistive technologies.

Well-designed GTK applications should provide:

* Accessible labels.
* Descriptive roles.
* Keyboard navigation.
* Focus information.
* Accessible control states.

### 🖆 Browser Accessibility

Modern browsers support accessibility interfaces and assistive technologies.

Examples include:

* Screen-reader navigation.
* Keyboard-only browsing.
* Text zoom.
* Page magnification.
* Caption support.
* Accessibility inspection tools.

Web developers should also follow semantic HTML and accessibility standards such as WCAG.

### 🖆 Inspecting Web Accessibility

Browser developer tools can help inspect:

* Accessible names.
* Accessible roles.
* Keyboard focus.
* ARIA attributes.
* Heading structure.
* Form labels.
* Color contrast.

These practices are important for developing accessible web applications on Linux and other operating systems.

# 🗁 Accessibility Troubleshooting

### 🖆 Screen Reader Does Not Speak

Check:

1. Whether Orca is installed.
2. Whether the screen reader is enabled.
3. Whether a speech synthesis engine is available.
4. Whether the audio output device is working.
5. Whether the application exposes accessibility information.

Inspect Orca:

```bash
command -v orca
```

Inspect Speech Dispatcher:

```bash
spd-say "Testing speech output"
```

If speech output does not work, inspect the installed speech engine and audio configuration.

### 🖆 Screen Magnifier Does Not Work

Check:

* Whether the GNOME magnifier is enabled.
* Whether the current desktop session supports the feature.
* Whether the configured shortcut is correct.
* Whether the GNOME session is functioning normally.

Inspect the magnifier setting:

```bash
gsettings get org.gnome.desktop.a11y.applications screen-magnifier-enabled
```

### 🖆 On-screen Keyboard Does Not Appear

Check:

1. Whether the on-screen keyboard is enabled.
2. Whether the current application supports text input through the desktop keyboard.
3. Whether the desktop session is running correctly.
4. Whether another virtual keyboard is interfering.

You can test an alternative keyboard:

```bash
onboard
```

### 🖆 Accessibility Shortcuts Do Not Work

Check the configured keyboard shortcuts through GNOME Settings.

Inspect accessibility-related settings:

```bash
gsettings list-recursively org.gnome.desktop.a11y.keyboard
```

Also verify that another application or desktop extension has not intercepted the same shortcut.

### 🖆 Application Is Not Screen-Reader Friendly

Possible causes include:

* Missing accessible labels.
* Incorrect accessibility roles.
* Poor keyboard navigation.
* Missing focus indicators.
* Inaccessible custom interface controls.
* Incomplete accessibility support.

For web applications, inspect the accessibility tree in browser developer tools and review the relevant HTML and ARIA implementation.

# 🗁 Practical Exercises

### 🖆 Exercise: Enable Large Text

Inspect the current scaling factor:

```bash
gsettings get org.gnome.desktop.interface text-scaling-factor
```

Set a larger text size:

```bash
gsettings set org.gnome.desktop.interface text-scaling-factor 1.5
```

Verify the result in GNOME applications.

Restore the default:

```bash
gsettings reset org.gnome.desktop.interface text-scaling-factor
```

### 🖆 Exercise: Configure Cursor Size

Set a larger cursor:

```bash
gsettings set org.gnome.desktop.interface cursor-size 48
```

Inspect the value:

```bash
gsettings get org.gnome.desktop.interface cursor-size
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.interface cursor-size
```

### 🖆 Exercise: Enable Screen Reader

Install Orca:

```bash
sudo apt install orca
```

Launch it:

```bash
orca
```

Open Orca preferences:

```bash
orca --setup
```

Explore speech rate, verbosity, and keyboard navigation.

### 🖆 Exercise: Configure Keyboard Accessibility

Open:

**Settings → Accessibility → Typing**

Enable Sticky Keys or Slow Keys.

Test how keyboard interaction changes.

Disable the feature after completing the exercise if it is not needed.

### 🖆 Exercise: Inspect GNOME Accessibility Settings

List accessibility schemas:

```bash
gsettings list-schemas | grep -i a11y
```

Inspect application accessibility settings:

```bash
gsettings list-recursively org.gnome.desktop.a11y.applications
```

Inspect keyboard accessibility settings:

```bash
gsettings list-recursively org.gnome.desktop.a11y.keyboard
```

Identify available settings and their current values.

### 🖆 Exercise: Test Web Accessibility

Open a website in your browser.

Test:

1. Navigate using only the keyboard.
2. Move through interactive elements using Tab.
3. Inspect the accessibility tree.
4. Check whether images have useful alternative text.
5. Check whether form controls have accessible labels.
6. Inspect text contrast.

Record any accessibility problems you discover.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is accessibility in an operating system?
2. What is the purpose of a screen reader?
3. What is Orca?
4. What does AT-SPI provide?
5. What is the difference between text scaling and screen magnification?
6. What is Sticky Keys?
7. What is Slow Keys?
8. What is Bounce Keys?
9. What is Mouse Keys?
10. What is the purpose of an on-screen keyboard?
11. What are visual alerts?
12. Which command launches GNOME Accessibility settings?
13. Which command changes the GNOME text-scaling factor?
14. Why should applications expose accessible labels and roles?
15. How can browser developer tools help evaluate accessibility?

### 🖆 Answers

1. Accessibility makes operating-system interfaces usable by people with different abilities and interaction requirements.
2. A screen reader communicates interface information through speech or Braille.
3. Orca is a Linux screen reader.
4. AT-SPI provides interfaces through which assistive technologies access application accessibility information.
5. Text scaling changes text size, while magnification enlarges a screen region or desktop view.
6. Sticky Keys allows modifier keys to remain logically active after being pressed.
7. Slow Keys delays accepting a keypress.
8. Bounce Keys ignores repeated keypresses within a configured interval.
9. Mouse Keys allows pointer movement and clicking through keyboard controls.
10. An on-screen keyboard provides an alternative method of entering text.
11. Visual alerts provide visual feedback for events normally indicated through sound.
12. `gnome-control-center accessibility`.
13. `gsettings set org.gnome.desktop.interface text-scaling-factor 1.5`.
14. Accessible labels and roles help assistive technologies communicate the purpose and state of interface elements.
15. They expose accessibility information, roles, names, focus behavior, and other implementation details.

# 🗁 Key Takeaways

* Accessibility improves the usability of Linux desktops for people with different needs.
* GNOME includes visual, hearing, keyboard, and pointing accessibility features.
* Orca provides screen-reader functionality.
* AT-SPI allows assistive technologies to interact with accessible applications.
* Text scaling and magnification improve visual accessibility.
* Sticky Keys, Slow Keys, and Bounce Keys support alternative keyboard interaction.
* Mouse Keys and Hover Click provide alternative pointing methods.
* Visual alerts and captions improve access to information normally communicated through audio.
* `gsettings` can configure many GNOME accessibility preferences.
* Application developers should provide accessible names, roles, keyboard navigation, and focus indicators.

# 🗁 Further Reading

* [GNOME Accessibility](https://help.gnome.org/users/gnome-help/stable/a11y.html.en)
* [Orca Screen Reader](https://orca.gnome.org/)
* [AT-SPI Documentation](https://gnome.pages.gitlab.gnome.org/at-spi2-core/)
* [Speech Dispatcher](https://github.com/brailcom/speechd)
* [eSpeak NG](https://github.com/espeak-ng/espeak-ng)
* [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/)
* [W3C Web Accessibility Initiative](https://www.w3.org/WAI/)
