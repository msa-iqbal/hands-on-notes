# Keyboard Layout and Shortcuts in Linux

Keyboard configuration controls how physical keyboard input is interpreted by the operating system and desktop environment.

Linux supports multiple keyboard layouts, input languages, keyboard models, modifier keys, and customizable shortcuts.

A properly configured keyboard makes it easier to:

* Type in different languages.
* Switch between keyboard layouts.
* Use application and system shortcuts.
* Customize modifier keys.
* Configure international keyboard input.
* Improve accessibility and productivity.
* Work efficiently in terminal environments.

This guide focuses on keyboard configuration in Linux, particularly Ubuntu with GNOME.

# 🗁 Understanding Keyboard Layouts

### 🖆 What Is a Keyboard Layout?

A keyboard layout determines which character or action is generated when a key is pressed.

For example, the same physical key can produce different characters depending on the selected layout.

Common keyboard layouts include:

* US English.
* UK English.
* US International.
* French AZERTY.
* German QWERTZ.
* Spanish.
* Bengali.
* Arabic.
* Russian.

### 🖆 Physical Keyboard vs. Keyboard Layout

A physical keyboard is the hardware device containing keys.

A keyboard layout is the software configuration that determines how those keys are interpreted.

For example, a keyboard physically printed with US QWERTY labels can be configured to use another layout. However, the printed key labels may no longer match the generated characters.

### 🖆 Common Keyboard Layout Types

| Layout | Key arrangement | Common usage |
|---|---|---|
| QWERTY | Standard English arrangement | United States and many other regions |
| AZERTY | French-oriented arrangement | France and Belgium |
| QWERTZ | German-oriented arrangement | Germany and Central Europe |
| Dvorak | Alternative character arrangement | Ergonomic typing preferences |
| Colemak | Alternative character arrangement | Typing efficiency preferences |

### 🖆 Understanding Input Sources

GNOME uses the term *Input Sources* for configured keyboard layouts and input methods.

An input source can represent:

* A keyboard layout.
* A language-specific keyboard configuration.
* An input method for entering complex scripts.
* A layout with additional characters and compose behavior.

You can configure multiple input sources and switch between them while working.

# 🗁 Configuring Keyboard Layouts in GNOME

### 🖆 Opening Keyboard Settings

On Ubuntu GNOME:

1. Open **Settings**.
2. Navigate to **Keyboard**.
3. Locate the **Input Sources** section.
4. Select the add-input-source option.
5. Search for the required language or layout.
6. Add the selected input source.

Depending on the Ubuntu and GNOME version, the interface may present keyboard layout configuration through a dedicated input-source dialog.

### 🖆 Adding Multiple Keyboard Layouts

For example, to use both English and Bengali:

1. Open **Settings → Keyboard**.
2. Select **Add Input Source**.
3. Search for English.
4. Select the required English layout.
5. Add Bengali using the available layout or input method.
6. Confirm that both sources appear in the input-source list.

The available Bengali input options depend on the installed input-method packages and desktop integration.

### 🖆 Removing a Keyboard Layout

To remove an input source:

1. Open **Settings → Keyboard**.
2. Locate the configured input source.
3. Select it.
4. Choose the remove option.
5. Confirm the change if prompted.

Removing an input source does not uninstall the corresponding language or input-method software.

### 🖆 Changing the Default Keyboard Layout

The default input source is normally the one selected when the desktop session starts.

To change it:

1. Open **Settings → Keyboard**.
2. Locate the input-source list.
3. Select the desired layout.
4. Move it to the preferred position if the interface provides ordering controls.

You can also select the current input source through the GNOME top bar when the keyboard indicator is visible.

# 🗁 Switching Between Keyboard Layouts

### 🖆 Using the Keyboard Shortcut

GNOME commonly uses the following shortcut to switch between configured input sources:

```text
Super + Space
```

The Super key is usually the Windows key on a standard PC keyboard.

To switch in the opposite direction, GNOME commonly supports:

```text
Shift + Super + Space
```

Shortcut behavior can vary depending on the desktop environment and configured key bindings.

### 🖆 Using the Top Bar

When multiple input sources are configured, GNOME may display an input-source indicator in the top bar.

To change layouts:

1. Select the input-source indicator.
2. Choose the required layout.
3. Start typing with the selected input source.

### 🖆 Checking the Current Input Source

Inspect GNOME's configured input sources:

```bash
gsettings get org.gnome.desktop.input-sources sources
```

Example output:

```text
[('xkb', 'us'), ('xkb', 'gb')]
```

This example indicates two XKB keyboard layouts:

* `us` — US English.
* `gb` — UK English.

Inspect the current input-source index:

```bash
gsettings get org.gnome.desktop.input-sources current
```

The value represents the selected source's position in the configured list.

# 🗁 Managing Keyboard Layouts with gsettings

### 🖆 Listing Configured Input Sources

```bash
gsettings get org.gnome.desktop.input-sources sources
```

### 🖆 Adding an Input Source

For GNOME configurations using XKB sources, you can set a list of layouts with:

```bash
gsettings set org.gnome.desktop.input-sources sources "[('xkb', 'us'), ('xkb', 'gb')]"
```

This example replaces the configured source list with US and UK English layouts.

**Important:** Setting this value replaces the existing list. Preserve any input methods or layouts that you still need before applying the command.

### 🖆 Selecting the First Input Source

```bash
gsettings set org.gnome.desktop.input-sources current 0
```

### 🖆 Selecting the Second Input Source

```bash
gsettings set org.gnome.desktop.input-sources current 1
```

The index starts at zero.

### 🖆 Resetting the Input Source Configuration

Reset the configured source list:

```bash
gsettings reset org.gnome.desktop.input-sources sources
```

Reset the current source selection:

```bash
gsettings reset org.gnome.desktop.input-sources current
```

Resetting these settings restores their schema defaults. It does not necessarily restore a previously customized layout list.

# 🗁 Understanding XKB

### 🖆 What Is XKB?

XKB stands for X Keyboard Extension.

It provides keyboard configuration capabilities used by the X Window System and also serves as a keyboard configuration foundation in many Linux desktop environments.

XKB handles concepts such as:

* Keyboard layouts.
* Layout variants.
* Modifier keys.
* Keyboard groups.
* Key symbols.
* Keyboard options.

### 🖆 Understanding Layout Codes

XKB uses short identifiers for keyboard layouts.

Examples:

| Layout code | Layout |
|---|---|
| `us` | US English |
| `gb` | UK English |
| `de` | German |
| `fr` | French |
| `es` | Spanish |
| `ru` | Russian |
| `bd` | Bengali |

Availability and naming should be checked against the installed XKB data.

### 🖆 Listing Available XKB Layouts

On Ubuntu and Debian-based systems, inspect the keyboard rules file:

```bash
grep -E '^! layout' /usr/share/X11/xkb/rules/evdev.lst
```

Search for a particular language:

```bash
grep -i 'bengali' /usr/share/X11/xkb/rules/evdev.lst
```

Search for a specific layout code:

```bash
grep -i '^bd' /usr/share/X11/xkb/rules/evdev.lst
```

The exact available layouts and variants depend on the installed XKB data.

### 🖆 Listing Keyboard Variants

Search the variants section:

```bash
grep -A1000 '^! variant' /usr/share/X11/xkb/rules/evdev.lst | head -n 40
```

A keyboard variant changes the behavior or arrangement of a particular layout.

Examples include alternative international layouts and language-specific variants.

# 🗁 Customizing Keyboard Shortcuts

### 🖆 What Are Keyboard Shortcuts?

Keyboard shortcuts allow users to perform actions by pressing one or more keys together.

They reduce reliance on mouse interaction and improve workflow efficiency.

Common shortcut categories include:

* System shortcuts.
* Window-management shortcuts.
* Workspace shortcuts.
* Application shortcuts.
* Accessibility shortcuts.
* Custom commands.

### 🖆 Opening Keyboard Shortcut Settings

On Ubuntu GNOME:

1. Open **Settings**.
2. Navigate to **Keyboard**.
3. Locate the **Keyboard Shortcuts** section.
4. Select a shortcut category.
5. Inspect or modify the assigned key combinations.

Depending on the GNOME version, custom shortcuts may be available through a dedicated section.

### 🖆 Common GNOME Shortcuts

| Shortcut | Action |
|---|---|
| `Super` | Open Activities Overview |
| `Super + A` | Open the application grid |
| `Super + Tab` | Switch between applications |
| `Alt + Tab` | Switch between windows or applications, depending on configuration |
| `Super + L` | Lock the screen |
| `Ctrl + Alt + T` | Open a terminal on many Ubuntu installations |
| `Super + Space` | Switch input sources |
| `Alt + F2` | Open the command entry dialog in GNOME on X11; availability differs by session and version |
| `Ctrl + Alt + Delete` | May display a logout or system dialog, depending on configuration |

Shortcuts may differ between GNOME versions, distributions, and customized desktop environments.

### 🖆 Understanding Modifier Keys

Modifier keys change the behavior of other keys when pressed together.

Common modifier keys include:

| Key | Typical meaning |
|---|---|
| Ctrl | Control |
| Alt | Alternate |
| Shift | Shift |
| Super | Windows or Command-style system key |
| Fn | Hardware-level function modifier on many laptops |

For example:

```text
Ctrl + C
```

Usually copies selected content in graphical applications.

```text
Ctrl + Shift + T
```

Often opens a new terminal tab in terminal applications.

# 🗁 Creating Custom Keyboard Shortcuts

### 🖆 Creating a Shortcut Through GNOME Settings

To create a custom shortcut:

1. Open **Settings → Keyboard**.
2. Locate **View and Customize Shortcuts** or the custom shortcuts section.
3. Select **Custom Shortcuts**.
4. Choose **Add Shortcut**.
5. Enter a descriptive name.
6. Enter the command to execute.
7. Assign a keyboard combination.
8. Save the shortcut.

The exact labels depend on the GNOME version.

### 🖆 Example: Open a Terminal

Create a shortcut with:

**Name:**

```text
Open Terminal
```

**Command:**

```bash
gnome-terminal
```

**Shortcut:**

```text
Ctrl + Alt + T
```

On installations using another terminal emulator, use its executable name instead.

### 🖆 Example: Open the File Manager

**Name:**

```text
Open File Manager
```

**Command:**

```bash
nautilus
```

**Shortcut:**

```text
Super + E
```

### 🖆 Example: Open a Web Browser

**Name:**

```text
Open Browser
```

**Command:**

```bash
xdg-open https://www.google.com
```

**Shortcut:**

```text
Ctrl + Alt + B
```

The default browser handles the URL.

### 🖆 Example: Launch a Custom Script

Create a script:

```bash
mkdir -p ~/.local/bin
nano ~/.local/bin/system-monitor.sh
```

Add:

```bash
#!/usr/bin/env bash

gnome-system-monitor
```

Make it executable:

```bash
chmod +x ~/.local/bin/system-monitor.sh
```

Use the following command when creating the shortcut:

```bash
/home/USERNAME/.local/bin/system-monitor.sh
```

Replace `USERNAME` with your actual Linux username.

Assign a convenient key combination to launch the script.

# 🗁 Managing Keyboard Shortcuts with gsettings

### 🖆 Listing GNOME Shortcut Schemas

GNOME stores many shortcut configurations in GSettings schemas.

List relevant schemas:

```bash
gsettings list-schemas | grep -E 'keybindings|media-keys|wm'
```

Common shortcut-related schemas include:

* `org.gnome.desktop.wm.keybindings`
* `org.gnome.settings-daemon.plugins.media-keys`
* `org.gnome.mutter.keybindings`

### 🖆 Listing Window Manager Shortcuts

```bash
gsettings list-recursively org.gnome.desktop.wm.keybindings
```

### 🖆 Inspecting Media Key Shortcuts

```bash
gsettings list-recursively org.gnome.settings-daemon.plugins.media-keys
```

### 🖆 Inspecting Mutter Shortcuts

```bash
gsettings list-recursively org.gnome.mutter.keybindings
```

### 🖆 Changing a Shortcut

For example, inspect the workspace switching shortcut:

```bash
gsettings get org.gnome.desktop.wm.keybindings switch-to-workspace-1
```

Set a new key combination:

```bash
gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-1 "['<Super>1']"
```

The exact key-binding key and available actions depend on the installed GNOME version.

### 🖆 Disabling a Shortcut

A shortcut can often be disabled by assigning an empty list:

```bash
gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-1 "[]"
```

This removes the configured key combination for that action.

### 🖆 Resetting a Shortcut

```bash
gsettings reset org.gnome.desktop.wm.keybindings switch-to-workspace-1
```

This restores the schema default for that key.

# 🗁 Understanding Keyboard Input Methods

### 🖆 Keyboard Layout vs. Input Method

A keyboard layout maps physical keys to characters.

An input method provides a more advanced mechanism for entering text.

Input methods are particularly useful for languages that require:

* Phonetic transliteration.
* Complex character composition.
* Multiple keystrokes for one character.
* Context-sensitive character selection.
* Candidate selection.

For example, Bengali phonetic input can allow a user to type Bengali words using Latin characters.

### 🖆 Common Linux Input Method Frameworks

| Framework | Description |
|---|---|
| IBus | Input method framework commonly integrated with GNOME |
| Fcitx5 | Flexible input method framework with support for many languages |
| XKB | Keyboard layout and key mapping system |
| Compose key | Allows character composition through key sequences |

### 🖆 Understanding IBus

IBus is commonly used on Ubuntu GNOME for multilingual input.

Inspect the IBus version:

```bash
ibus version
```

Inspect configured input engines:

```bash
ibus list-engine
```

Inspect current IBus configuration:

```bash
ibus read-config
```

Available commands may vary with the installed IBus version.

### 🖆 Installing IBus

On Ubuntu:

```bash
sudo apt update
sudo apt install ibus
```

For a specific language, install the relevant input-engine package when available.

For example, Bengali input support may be provided through an appropriate language-specific engine or package.

After installing a new input engine:

1. Open keyboard or input-method settings.
2. Add the new input source.
3. Select the required language and input method.
4. Test typing in a text editor.

### 🖆 Understanding Fcitx5

Fcitx5 is another input method framework.

Install it with:

```bash
sudo apt update
sudo apt install fcitx5
```

Additional language engines may require separate packages.

For example, inspect available Bengali-related packages:

```bash
apt search fcitx5 | grep -i bengali
```

Input-method integration depends on the desktop session, installed toolkit modules, and environment configuration.

Avoid running multiple input-method frameworks simultaneously unless the configuration specifically requires it.

# 🗁 Bengali Keyboard Input on Ubuntu

### 🖆 Using a Bengali Keyboard Layout

Ubuntu may provide Bengali layouts through its XKB keyboard data.

Search available layouts:

```bash
grep -i 'bengali' /usr/share/X11/xkb/rules/evdev.lst
```

You can add an available Bengali layout through:

**Settings → Keyboard → Input Sources**

The layout determines which Bengali characters correspond to physical keys.

### 🖆 Using Bengali Phonetic Input

A phonetic input method allows Bengali text to be entered by typing Latin characters.

For example, a phonetic engine may convert a Latin-character sequence into Bengali script.

The exact conversion depends on the selected engine and its dictionary.

### 🖆 Bengali Font Support

Keyboard input and font rendering are separate concerns.

A keyboard layout or input method determines which characters are entered.

A font determines how those characters are displayed.

For Bengali text rendering, install suitable Bengali fonts:

```bash
sudo apt update
sudo apt install fonts-beng fonts-noto-core
```

Refresh the font cache:

```bash
fc-cache -f -v
```

Check installed Bengali fonts:

```bash
fc-list :lang=bn family
```

If Bengali characters appear as boxes or disconnected glyphs, investigate font availability and text-rendering support rather than changing the keyboard layout alone.

# 🗁 Customizing Modifier Keys

### 🖆 Understanding Modifier-Key Configuration

Some users prefer to change the behavior of modifier keys.

Examples include:

* Caps Lock behaving as an additional Ctrl key.
* Caps Lock behaving as Escape.
* Swapping Ctrl and Caps Lock.
* Changing Alt and Super behavior.

Such changes can be useful for programming, terminal work, and alternative keyboard workflows.

### 🖆 Inspecting XKB Options

On Ubuntu, inspect available keyboard options:

```bash
grep -A1000 '^! option' /usr/share/X11/xkb/rules/evdev.lst | head -n 80
```

### 🖆 Using GNOME Keyboard Options

Some XKB options can be configured through GNOME settings or keyboard configuration tools.

Inspect the current XKB options:

```bash
gsettings get org.gnome.desktop.input-sources xkb-options
```

### 🖆 Example: Caps Lock as Ctrl

Set Caps Lock to behave as an additional Ctrl key:

```bash
gsettings set org.gnome.desktop.input-sources xkb-options "['ctrl:nocaps']"
```

### 🖆 Example: Swap Caps Lock and Ctrl

```bash
gsettings set org.gnome.desktop.input-sources xkb-options "['ctrl:swapcaps']"
```

### 🖆 Example: Caps Lock as Escape

```bash
gsettings set org.gnome.desktop.input-sources xkb-options "['caps:escape']"
```

### 🖆 Resetting XKB Options

```bash
gsettings reset org.gnome.desktop.input-sources xkb-options
```

These examples replace the complete XKB option list. If you already use other custom options, preserve them when applying a new configuration.

The availability and behavior of individual XKB options depend on the installed XKB rules and desktop session.

# 🗁 Keyboard Configuration in the Terminal

### 🖆 Using localectl

`localectl` manages system locale and keyboard configuration through systemd.

Inspect the current configuration:

```bash
localectl status
```

The output may include:

* System locale.
* Virtual console keyboard layout.
* X11 keyboard layout.
* X11 keyboard model.
* X11 keyboard variant.
* X11 keyboard options.

### 🖆 Listing Available Keyboard Maps

```bash
localectl list-keymaps
```

This lists keyboard maps available for virtual consoles.

### 🖆 Listing Available X11 Keyboard Layouts

```bash
localectl list-x11-keymap-layouts
```

### 🖆 Listing Available X11 Keyboard Variants

```bash
localectl list-x11-keymap-variants us
```

Replace `us` with the desired layout code.

### 🖆 Setting the System Keyboard Layout

For example:

```bash
sudo localectl set-x11-keymap us
```

This configures the system's X11 keyboard layout.

It does not necessarily change the active GNOME input-source selection in the current desktop session.

### 🖆 Setting the Virtual Console Keyboard Layout

For example:

```bash
sudo localectl set-keymap us
```

This configures the keyboard map for virtual consoles.

The console layout and graphical desktop input-source configuration are separate settings.

# 🗁 Keyboard Troubleshooting

### 🖆 Keyboard Layout Not Switching

Possible causes include:

* Only one input source is configured.
* The switching shortcut was changed.
* Another application captures the key combination.
* Desktop input-source settings are inconsistent.

Inspect the configured sources:

```bash
gsettings get org.gnome.desktop.input-sources sources
```

Inspect the current source:

```bash
gsettings get org.gnome.desktop.input-sources current
```

Open **Settings → Keyboard** and verify that multiple input sources are configured.

### 🖆 Incorrect Characters When Typing

Possible causes include:

* Incorrect keyboard layout.
* Wrong keyboard variant.
* Unexpected modifier-key configuration.
* Input-method configuration problems.

Check the selected layout in the GNOME top bar and compare it with the physical keyboard.

### 🖆 Keyboard Shortcuts Not Working

Check the following:

1. Verify the assigned shortcut.
2. Check whether another action uses the same key combination.
3. Inspect the relevant GSettings schema.
4. Check whether the application intercepts the shortcut.
5. Confirm that the shortcut is supported by the current desktop session.

Inspect window-manager shortcuts:

```bash
gsettings list-recursively org.gnome.desktop.wm.keybindings
```

### 🖆 Custom Shortcut Does Not Launch an Application

Check whether the command exists:

```bash
command -v gnome-terminal
```

Check the executable permissions of custom scripts:

```bash
ls -l ~/.local/bin/
```

Run the command directly in a terminal to identify errors.

Use an absolute path when configuring a custom script shortcut if command lookup is unreliable.

### 🖆 Bengali Text Cannot Be Entered

Check:

1. Whether a Bengali input source is configured.
2. Whether the required input method is installed.
3. Whether the input method is running.
4. Whether the selected engine supports the desired input method.
5. Whether the target application supports the configured input framework.

Inspect IBus engines:

```bash
ibus list-engine
```

Inspect installed Bengali-related packages:

```bash
apt list --installed 2>/dev/null | grep -iE 'beng|ibus|fcitx'
```

### 🖆 Bengali Characters Appear as Boxes

Check whether suitable Bengali fonts are installed:

```bash
fc-list :lang=bn family
```

Install appropriate fonts if necessary:

```bash
sudo apt install fonts-beng fonts-noto-core
```

Refresh the font cache:

```bash
fc-cache -f -v
```

Restart the affected application after installing fonts.

# 🗁 Practical Exercises

### 🖆 Exercise: Configure Two Keyboard Layouts

1. Open **Settings → Keyboard**.
2. Add US English.
3. Add another available layout.
4. Verify that both input sources are listed.
5. Switch between them using `Super + Space`.
6. Test the character mapping in a text editor.

### 🖆 Exercise: Create a Custom Shortcut

Create a shortcut that launches the terminal.

Use:

```bash
gnome-terminal
```

Assign a convenient key combination and test it.

### 🖆 Exercise: Configure Caps Lock as Escape

Apply:

```bash
gsettings set org.gnome.desktop.input-sources xkb-options "['caps:escape']"
```

Test the behavior in a terminal or text editor.

Reset the configuration afterward:

```bash
gsettings reset org.gnome.desktop.input-sources xkb-options
```

### 🖆 Exercise: Inspect Keyboard Configuration

Run:

```bash
localectl status
```

Then inspect GNOME input sources:

```bash
gsettings get org.gnome.desktop.input-sources sources
```

Compare the system keyboard configuration with the active desktop input-source configuration.

### 🖆 Exercise: Configure Bengali Input

1. Search for available Bengali layouts or input engines.
2. Install the required input-method package if necessary.
3. Add the Bengali input source.
4. Switch to it.
5. Type Bengali text in a text editor.
6. Verify that Bengali fonts render correctly.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the difference between a physical keyboard and a keyboard layout?
2. What does an input source represent in GNOME?
3. Which shortcut commonly switches input sources in GNOME?
4. What is XKB?
5. What is the purpose of an input method?
6. What is the difference between IBus and Fcitx5?
7. Which command displays configured GNOME keyboard layouts?
8. Which command displays the system keyboard configuration?
9. How can Caps Lock be configured as Escape?
10. Why can Bengali text input fail even when Bengali fonts are installed?

### 🖆 Answers

1. A physical keyboard is hardware; a keyboard layout determines how its keys are interpreted.
2. It represents a configured keyboard layout or input method.
3. `Super + Space`.
4. XKB is the X Keyboard Extension, a keyboard configuration system used by Linux graphical environments.
5. It provides mechanisms for entering languages and characters that require more than a simple physical-key mapping.
6. Both are input-method frameworks, but they have different architectures, integrations, and available engines.
7. `gsettings get org.gnome.desktop.input-sources sources`.
8. `localectl status`.
9. Configure the XKB option `caps:escape`.
10. Font installation controls character rendering, while text entry depends on the keyboard layout or input method.

# 🗁 Key Takeaways

* Keyboard layouts determine how physical keys generate characters.
* GNOME supports multiple input sources and keyboard-layout switching.
* `Super + Space` commonly switches between configured input sources.
* XKB provides keyboard layouts, variants, and modifier-key configuration.
* GNOME keyboard shortcuts can be managed through Settings and GSettings.
* IBus and Fcitx5 provide input-method frameworks for multilingual typing.
* Bengali text input and Bengali font rendering are separate configuration concerns.
* `localectl` manages system-level keyboard configuration, while GNOME manages graphical input sources.
* Custom shortcuts can launch applications, execute commands, and run scripts.

# 🗁 Further Reading

* [GNOME Help — Keyboard](https://help.gnome.org/users/gnome-help/stable/keyboard.html.en)
* [GNOME Help — Keyboard Layouts](https://help.gnome.org/users/gnome-help/stable/keyboard-layouts.html.en)
* [X Keyboard Configuration](https://www.x.org/wiki/XKB/)
* [IBus Documentation](https://github.com/ibus/ibus)
* [Fcitx5 Documentation](https://fcitx-im.org/wiki/Fcitx_5)
* [systemd localectl Manual](https://www.freedesktop.org/software/systemd/man/latest/localectl.html)
