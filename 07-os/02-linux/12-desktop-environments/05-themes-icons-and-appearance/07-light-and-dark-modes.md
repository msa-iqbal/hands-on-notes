# Light and Dark Modes

Light and dark modes control the visual appearance of desktop interfaces by changing background colors, foreground colors, surfaces, borders, and other UI elements.

GNOME supports color-scheme preferences that applications can use to select an appropriate appearance. Ubuntu's GNOME-based desktop also provides appearance settings for switching between light and dark styles.

This guide explains how light and dark modes work in GNOME, how to configure them, and how to troubleshoot applications that do not follow the selected appearance.

# 🗁 Understanding Light and Dark Modes

### 🖆 Light Mode

Light mode uses light backgrounds with dark text and interface elements.

Common characteristics include:

* Light application backgrounds.
* Dark text and icons.
* Light menus, dialogs, and panels.
* High contrast in brightly lit environments.
* A traditional desktop appearance.

### 🖆 Dark Mode

Dark mode uses dark backgrounds with light text and interface elements.

Common characteristics include:

* Dark application backgrounds.
* Light text and icons.
* Dark menus, dialogs, and panels.
* Reduced overall screen brightness when using dark interfaces.
* A consistent dark appearance across compatible applications.

### 🖆 System Color Scheme

GNOME provides a system-wide color-scheme preference that compatible applications can read.

The commonly used color-scheme values are:

| Value | Description |
|---|---|
| `default` | Allow applications to use their default appearance |
| `prefer-light` | Prefer light application interfaces |
| `prefer-dark` | Prefer dark application interfaces |

Applications are not required to follow this preference. Their behavior depends on toolkit support, application configuration, and theme compatibility.

# 🗁 Configuring Light and Dark Modes in GNOME

### 🖆 Using Ubuntu Settings

Ubuntu provides an appearance configuration interface.

To change the desktop appearance:

1. Open **Settings**.
2. Select **Appearance**.
3. Locate the **Style** section.
4. Select **Light** or **Dark**.
5. Observe the desktop and compatible application interfaces.

<escape>Depending on the Ubuntu and GNOME version, the exact labels and available appearance options may differ.</escape>

### 🖆 Understanding the Appearance Options

The available appearance options generally include:

| Option | Purpose |
|---|---|
| Light | Uses the light interface style |
| Dark | Uses the dark interface style |
| Wallpaper | Controls the desktop background |
| Dock appearance | May provide related visual customization |

Changing the desktop style does not necessarily change every application. Some applications maintain their own theme preferences.

# 🗁 Configuring Color Schemes with gsettings

### 🖆 Reading the Current Color Scheme

Use the following command:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Example output:

```text
'prefer-dark'
```

The output indicates that the system prefers dark application interfaces.

### 🖆 Enabling Dark Mode

Run:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

Compatible applications should use their dark appearance.

### 🖆 Enabling Light Mode

Run:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-light'
```

Compatible applications should use their light appearance.

### 🖆 Returning to the Default Appearance

Run:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'default'
```

This restores the default color-scheme preference.

The result depends on each application's own default appearance and configuration.

### 🖆 Verifying the Setting

Run:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

You can also inspect the available values:

```bash
gsettings range org.gnome.desktop.interface color-scheme
```

This displays the accepted values for the setting on the current system.

# 🗁 Configuring the Legacy GTK Theme Preference

### 🖆 Understanding gtk-theme

GTK applications can use a GTK theme to determine the appearance of widgets, controls, menus, and other interface elements.

The legacy GTK theme preference is stored in:

```text
org.gnome.desktop.interface gtk-theme
```

Read its current value:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Example:

```text
'Yaru'
```

### 🖆 Inspecting Available GTK Themes

List installed GTK theme directories:

```bash
ls /usr/share/themes/
```

Also inspect themes installed for the current user:

```bash
ls ~/.themes/
```

Some newer GTK applications use GTK 4 styling and may not follow traditional GTK 3 theme settings.

### 🖆 Changing the GTK Theme

If a compatible theme is installed, select it with:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Yaru-dark'
```

Replace `Yaru-dark` with the exact installed theme name.

Read the setting again:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

The GTK theme preference and system color-scheme preference are related but separate settings. Changing one does not guarantee that every application will change its appearance.

# 🗁 Light and Dark Modes in GTK Applications

### 🖆 GTK 3 Applications

GTK 3 applications commonly use GTK theme definitions and CSS styling.

Their appearance may depend on:

* The selected GTK theme.
* Application-specific theme settings.
* GTK configuration files.
* Whether the application supports the system color-scheme preference.

Some GTK 3 applications may require a theme with separate light and dark variants.

### 🖆 GTK 4 Applications

GTK 4 applications use a newer styling system.

Many GTK 4 applications support the desktop color-scheme preference through GTK's settings and style system.

However, application developers can implement their own appearance preferences or styling behavior.

### 🖆 GTK 4 Color Scheme Environment Variable

GTK 4 supports the `GTK_THEME` environment variable for selecting a GTK theme in supported contexts.

For example:

```bash
GTK_THEME=Adwaita:dark gnome-calculator
```

This launches GNOME Calculator with a dark Adwaita theme when supported by the application and installed GTK version.

This variable is primarily useful for testing and troubleshooting. It is not a universal replacement for the desktop color-scheme preference.

# 🗁 Dark Mode in Other Applications

### 🖆 Chromium and Google Chrome

Chromium-based browsers may follow the operating system's preferred color scheme, depending on their version and configuration.

For Google Chrome:

1. Open Chrome.
2. Navigate to `chrome://settings/appearance`.
3. Locate the appearance options.
4. Select the preferred browser appearance.

The browser's theme configuration can override or differ from the system preference.

### 🖆 Brave Browser

For Brave:

1. Open Brave.
2. Navigate to `brave://settings/appearance`.
3. Find the appearance or theme options.
4. Select the preferred style.

You can also inspect browser behavior with web content using:

```javascript
window.matchMedia('(prefers-color-scheme: dark)').matches
```

A result of `true` means the browser currently reports a dark preferred color scheme to the page.

### 🖆 Firefox

Firefox provides its own theme selection.

To configure it:

1. Open Firefox.
2. Open the application menu.
3. Select **Add-ons and themes**.
4. Open the **Themes** section.
5. Enable a light, dark, or system theme.

Firefox also supports the operating system's preferred color scheme when using the appropriate system theme.

### 🖆 Visual Studio Code

Visual Studio Code has an independent color-theme configuration.

To change it:

1. Open Visual Studio Code.
2. Press `Ctrl + K`, then `Ctrl + T`.
3. Select a light or dark color theme.

You can also configure it through `settings.json`:

```json
{
  "workbench.colorTheme": "Default Dark Modern"
}
```

To use a light theme:

```json
{
  "workbench.colorTheme": "Default Light Modern"
}
```

The editor theme is independent of the GNOME GTK theme.

# 🗁 Understanding Color Scheme Detection in Web Applications

### 🖆 prefers-color-scheme

Modern web applications can detect the user's preferred color scheme through the CSS `prefers-color-scheme` media feature.

Example CSS:

```css
:root {
  color-scheme: light;
  background: #ffffff;
  color: #222222;
}

@media (prefers-color-scheme: dark) {
  :root {
    color-scheme: dark;
    background: #181818;
    color: #f5f5f5;
  }
}
```

The `color-scheme` CSS property informs the browser which color schemes an element supports.

### 🖆 Detecting the Preferred Scheme with JavaScript

```javascript
const darkMode = window.matchMedia(
  '(prefers-color-scheme: dark)'
);

console.log(darkMode.matches);
```

Listen for changes:

```javascript
const mediaQuery = window.matchMedia(
  '(prefers-color-scheme: dark)'
);

mediaQuery.addEventListener('change', (event) => {
  console.log(
    event.matches ? 'Dark mode enabled' : 'Light mode enabled'
  );
});
```

This allows web applications to respond when the system preference changes.

### 🖆 Implementing a Theme Override

A web application can provide its own light and dark mode controls.

Example:

```javascript
document.documentElement.dataset.theme = 'dark';
```

Corresponding CSS:

```css
:root[data-theme='light'] {
  color-scheme: light;
}

:root[data-theme='dark'] {
  color-scheme: dark;
}
```

An application-specific theme override may take precedence over the operating system preference.

# 🗁 Automatic Light and Dark Mode Switching

### 🖆 Understanding Automatic Switching

Automatic appearance switching changes the interface according to a schedule or another condition.

Possible approaches include:

* Time-based switching.
* Desktop extensions.
* Application-specific scheduling.
* Custom scripts that update GNOME settings.

GNOME's standard color-scheme preference does not itself provide a universal sunrise-and-sunset scheduler.

### 🖆 Checking Available GNOME Extensions

Open the Extensions application or visit the GNOME Extensions website to inspect extensions compatible with your GNOME version.

Some extensions provide scheduled theme switching.

Before installing an extension, check:

* GNOME Shell compatibility.
* Supported Ubuntu releases.
* Maintenance activity.
* Required permissions.
* Whether it changes the system color scheme or only the shell theme.

### 🖆 Creating a Simple Scheduled Script

The following script selects a dark appearance:

```bash
#!/usr/bin/env bash

gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

Save it as:

```text
~/bin/enable-dark-mode.sh
```

Make it executable:

```bash
chmod +x ~/bin/enable-dark-mode.sh
```

A corresponding light-mode script:

```bash
#!/usr/bin/env bash

gsettings set org.gnome.desktop.interface color-scheme 'prefer-light'
```

Save it as:

```text
~/bin/enable-light-mode.sh
```

These scripts can be invoked manually or scheduled through a user-level scheduling mechanism.

# 🗁 Troubleshooting Light and Dark Modes

### 🖆 Applications Do Not Follow Dark Mode

Check the system preference:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Check the GTK theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

If the system preference is correct but an application remains light, investigate its own appearance settings and toolkit support.

### 🖆 GTK Applications Have Inconsistent Appearance

Possible causes include:

* GTK 3 and GTK 4 theme differences.
* Unsupported theme definitions.
* Application-specific appearance preferences.
* Flatpak application theme integration.
* Applications using a different UI toolkit.

Inspect the application toolkit and its installed theme dependencies before changing global configuration.

### 🖆 Flatpak Applications Ignore the Selected Theme

Flatpak applications run in a sandbox and may not have access to every host theme.

Inspect installed applications:

```bash
flatpak list --app
```

Inspect available theme runtimes:

```bash
flatpak list --runtime | grep -i theme
```

A compatible Flatpak theme extension may be required for an application to use a particular theme.

The exact extension depends on the application's runtime and theme.

### 🖆 Some Applications Remain Dark After Switching to Light

Check whether the application has an independent theme preference.

For GTK applications, inspect the GTK theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

For browsers and development tools, inspect their own appearance settings.

Some applications may need to be restarted before their appearance updates.

### 🖆 Resetting the Color Scheme

To return to the default color-scheme preference:

```bash
gsettings reset org.gnome.desktop.interface color-scheme
```

To reset the GTK theme preference:

```bash
gsettings reset org.gnome.desktop.interface gtk-theme
```

Resetting these preferences does not remove installed themes.

# 🗁 Best Practices

### 🖆 Keep the System Preference Consistent

Use the GNOME color-scheme preference as the primary system-level appearance setting.

Allow compatible applications to follow it unless there is a specific reason to override their appearance.

### 🖆 Prefer Compatible Themes

Choose themes that explicitly support the relevant GTK versions.

A theme designed for GTK 3 may not work correctly with GTK 4 applications.

### 🖆 Avoid Mixing Too Many Theme Overrides

Combining several independent appearance mechanisms can create inconsistent interfaces.

For example:

* A GNOME dark color-scheme preference.
* A manually selected light GTK theme.
* A browser-specific dark theme.
* An application-specific light theme.

Use independent overrides only when their behavior is intentional.

### 🖆 Consider Accessibility

When selecting a color scheme, consider:

* Text contrast.
* Font readability.
* Icon visibility.
* Focus indicators.
* Color-blind accessibility.
* Application-specific contrast settings.

Dark mode is not automatically more accessible for every user or every display environment.

# 🗁 Practical Exercises

### 🖆 Exercise: Switch Between Light and Dark Modes

1. Open Ubuntu Settings.
2. Select Appearance.
3. Switch to Dark.
4. Open several GTK applications.
5. Switch to Light.
6. Compare the appearance of the same applications.

### 🖆 Exercise: Configure the Color Scheme with gsettings

Run:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Set dark mode:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

Verify:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Then switch back to light mode.

### 🖆 Exercise: Test Browser Color Scheme Detection

Open a browser's developer console and execute:

```javascript
window.matchMedia('(prefers-color-scheme: dark)').matches
```

Change the desktop color scheme and execute the command again.

Observe whether the reported preference changes.

### 🖆 Exercise: Compare GTK 3 and GTK 4 Applications

1. Select a dark system color scheme.
2. Open a GTK 3 application.
3. Open a GTK 4 application.
4. Compare their interface appearance.
5. Record which applications follow the system preference.
6. Investigate any applications that use independent theme settings.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the purpose of the GNOME `color-scheme` setting?
2. What is the difference between `prefer-light` and `prefer-dark`?
3. Does changing the system color scheme guarantee that every application changes its appearance?
4. Which command displays the current color-scheme preference?
5. How can you configure a GTK theme independently of the system color scheme?
6. What does the CSS `prefers-color-scheme` media feature detect?
7. Why might a Flatpak application fail to use a host GTK theme?
8. Why should GTK 3 and GTK 4 theme compatibility be considered separately?

### 🖆 Answers

1. It communicates the preferred application color scheme to compatible applications.
2. `prefer-light` requests a light appearance, while `prefer-dark` requests a dark appearance.
3. No. Applications can use independent appearance settings or lack support.
4. `gsettings get org.gnome.desktop.interface color-scheme`
5. Use the `gtk-theme` key under `org.gnome.desktop.interface`.
6. It detects the preferred color scheme reported by the user's environment.
7. Its sandbox may not expose the required host theme resources.
8. GTK 3 and GTK 4 use different theme and styling systems.

# 🗁 Key Takeaways

* GNOME provides a system-level color-scheme preference.
* The main color-scheme values are `default`, `prefer-light`, and `prefer-dark`.
* Ubuntu provides graphical appearance controls through Settings.
* The `gsettings` command allows direct configuration and inspection.
* GTK theme selection and system color-scheme preferences are separate settings.
* Applications may implement their own appearance preferences.
* Web applications can detect the preferred color scheme using CSS and JavaScript.
* Flatpak applications may require compatible theme extensions.
* Automatic switching generally requires an extension, scheduler, or custom script.

# 🗁 Further Reading

* [GNOME Desktop Interface Settings](https://help.gnome.org/users/gnome-help/stable/)
* [GSettings Documentation](https://docs.gtk.org/gio/class.Settings.html)
* [GTK 4 Documentation](https://docs.gtk.org/gtk4/)
* [GTK CSS Overview](https://docs.gtk.org/gtk4/css-overview.html)
* [MDN: prefers-color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme)
* [MDN: Window.matchMedia()](https://developer.mozilla.org/en-US/docs/Web/API/Window/matchMedia)
* [Flatpak Documentation](https://docs.flatpak.org/)
